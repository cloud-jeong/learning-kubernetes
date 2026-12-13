# Day 7. 리소스 관리 · 오토스케일링 · 고급 스케줄링

> 교재 범위: 리소스 관리 (PDF p.153–164), Auto-scaling & Advanced scheduling (p.165–192)
> 예제: Dify api/worker 리소스·HPA, 로컬 LLM(vLLM) GPU 노드 배치, Weaviate 분산 배치 / Archestra MCP Pod 리소스 기본값, HPA·PDB

## 학습 목표
1. requests와 limits의 차이, 그리고 그것이 스케줄링·QoS·OOMKill에 미치는 영향을 설명할 수 있다.
2. LimitRange와 ResourceQuota로 네임스페이스 리소스를 통제할 수 있다.
3. HPA로 Pod 수를 자동 조절하고, VPA·Cluster Autoscaler·PDB의 역할을 구분할 수 있다.
4. Taint/Toleration, Node Affinity, Pod (Anti-)Affinity로 Pod 배치를 제어할 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 6 복습 |
| 0:05–0:25 | requests/limits, 스케줄링, OOMKill, QoS |
| 0:25–0:35 | LimitRange, ResourceQuota, 모니터링 |
| 0:35–0:50 | HPA, VPA, Cluster Autoscaler, PDB |
| 0:50–0:55 | 휴식 |
| 0:55–1:10 | Taint/Toleration, Node Affinity, Pod Affinity/Anti-Affinity |
| 1:10–1:25 | 실습: HPA 부하 테스트, Taint/Affinity |
| 1:25–1:30 | 전체 과정 정리 |

---

## 1. 컨테이너 리소스 requests / limits (교재 p.154–156)

| | requests (요청량) | limits (한계) |
|---|---|---|
| 의미 | "최소 이만큼은 보장해 줘" | "이 이상은 못 씀" |
| 누가 사용? | **스케줄러** (노드 선택) | **kubelet/커널 cgroup** (실행 중 제한) |
| CPU 초과 시 | – | **스로틀링** (느려질 뿐, 죽지 않음) — CPU는 압축 가능 리소스 |
| 메모리 초과 시 | – | **OOMKilled** (종료코드 137) — 메모리는 압축 불가 |

### 스케줄링은 "실제 사용량"이 아니라 "requests 합계"로 (p.154–155)
- 노드의 `Allocatable`(Capacity - 시스템 예약) 중 **이미 배정된 requests 합계**를 빼고 남은 만큼만 배치 가능.
- 실제 CPU가 놀고 있어도 requests 합이 꽉 차면 → 새 Pod는 **Pending**.
  ```bash
  kubectl describe node <node> | sed -n '/Allocatable/,/Events/p'    # Allocated resources 확인
  ```
- 남는 CPU 시간은 **requests 비율대로** 나눠 씀 (p.155).

![스케줄러는 실제 사용량이 아니라 requests 합계만 본다](./images/p154.png)
*📖 교재 p.154 — 스케줄러는 실제 사용량이 아니라 requests 합계만 본다*

![남는 CPU는 requests 비율대로 분배](./images/p155.png)
*📖 교재 p.155 — 남는 CPU는 requests 비율대로 분배*

### 예제 7-1. Dify 컴포넌트별 리소스 설계 (시작점 예시)

| 컴포넌트 | 특성 | requests | limits |
|---|---|---|---|
| `api` (Flask/Gunicorn) | 요청 처리, LLM 스트리밍 대기 많음 | cpu 500m, mem 1Gi | mem 2Gi |
| `worker` (Celery) | 문서 파싱·임베딩, **메모리 급증** | cpu 1, mem 2Gi | mem 4Gi |
| `web` (Next.js) | 가벼움 | cpu 100m, mem 256Mi | mem 512Mi |
| `sandbox` | 사용자 코드, 폭주 가능 | cpu 250m, mem 512Mi | cpu 1, mem 1Gi |
| PostgreSQL | 안정성 최우선 | cpu 1, mem 2Gi | cpu 1, mem 2Gi (Guaranteed) |

```yaml
resources:
  requests: { cpu: "1", memory: 2Gi }
  limits:   { memory: 4Gi }        # CPU limit은 생략하는 운영 방식도 많음(스로틀링 회피)
```

**Archestra의 MCP 서버 Pod 기본값** (환경변수로 조정):
| 변수 | 기본값 |
|---|---|
| `ARCHESTRA_ORCHESTRATOR_MCP_SERVER_CPU_REQUEST` | `50m` |
| `ARCHESTRA_ORCHESTRATOR_MCP_SERVER_MEMORY_REQUEST` | `128Mi` |
| `ARCHESTRA_ORCHESTRATOR_MCP_SERVER_MEMORY_LIMIT` | `512Mi` |
| `..._EPHEMERAL_STORAGE_REQUEST / LIMIT` | `256Mi` / `1Gi` |
→ MCP 서버는 수십 개가 뜰 수 있으므로 **requests를 작게** 잡아 많이 배치하고, **메모리 limit으로 폭주를 차단**하는 설계.

### 컨테이너가 보는 리소스의 함정 (p.156)
- 컨테이너 안에서 `free`, `top`, `nproc`은 **노드 전체** 값을 보여 줄 수 있다.
- 예: Gunicorn `workers = CPU 코어 수 × 2 + 1` 자동 설정 → 64코어 노드에서 129개 프로세스 → limit 2Gi에서 즉시 OOM!
- 해결: Dify처럼 워커 수를 환경변수로 명시 (`SERVER_WORKER_AMOUNT`, `CELERY_WORKER_AMOUNT`), 또는 Downward API로 limit 전달 (Day 5).

---

## 2. Pod QoS 클래스 (교재 p.157–159)

| QoS | 조건 | 노드 메모리 부족 시 |
|---|---|---|
| **BestEffort** | requests/limits 모두 없음 | **가장 먼저** 종료 |
| **Burstable** | 그 외 (일부만 설정, requests < limits) | 그다음 |
| **Guaranteed** | 모든 컨테이너가 cpu·mem **requests = limits** | 가장 마지막 |

![QoS 클래스: BestEffort / Burstable / Guaranteed](./images/p157.png)
*📖 교재 p.157 — QoS 클래스: BestEffort / Burstable / Guaranteed*

![requests·limits 조합별 QoS 결정표](./images/p158.png)
*📖 교재 p.158 — requests·limits 조합별 QoS 결정표*

같은 QoS끼리는 **requests 대비 실제 사용량 비율**이 큰 쪽이 먼저 종료(OOM score).

![메모리 부족 시 종료 순서](./images/p159.png)
*📖 교재 p.159 — 메모리 부족 시 종료 순서*

```bash
kubectl -n dify get po -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
```
> 설계 예: PostgreSQL = Guaranteed, api/worker = Burstable, 일회성 실험 Pod = BestEffort.

---

## 3. 네임스페이스 리소스 통제 (교재 p.160–163)

### 3.1 LimitRange – 개별 Pod/컨테이너 기본값·범위
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: mcp-defaults
  namespace: archestra
spec:
  limits:
    - type: Container
      default:        { memory: 512Mi }          # limits 미지정 시
      defaultRequest: { cpu: 50m, memory: 128Mi } # requests 미지정 시
      max:            { cpu: "2", memory: 4Gi }   # 이보다 큰 컨테이너 거부
    - type: PersistentVolumeClaim
      max: { storage: 50Gi }
```
→ 사용자가 리소스를 안 적은 MCP 서버를 등록해도 기본값이 자동 주입 (Admission, Day 6).

### 3.2 ResourceQuota – 네임스페이스 총량

![LimitRange(개별) vs ResourceQuota(네임스페이스 총량)](./images/p162.png)
*📖 교재 p.162 — LimitRange(개별) vs ResourceQuota(네임스페이스 총량)*
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: archestra-quota
  namespace: archestra
spec:
  hard:
    requests.cpu: "8"
    requests.memory: 16Gi
    limits.memory: 32Gi
    pods: "100"                       # MCP 서버 무한 생성 방지
    count/deployments.apps: "50"
    persistentvolumeclaims: "10"
    requests.storage: 200Gi
```
- 새로 생성/수정되는 리소스에만 적용.
- ⚠️ cpu/memory Quota가 있으면 **requests/limits가 없는 Pod는 생성 거부** → **LimitRange와 함께** 만들 것 (p.161).
- 💬 멀티테넌트 시나리오: 팀별 ns(`dify-team-a`, `dify-team-b`)에 Quota를 걸어 한 팀이 클러스터를 독점하지 못하게.

```bash
kubectl -n archestra describe quota
```

### 3.3 모니터링 (p.164)
- kubelet 내장 **cAdvisor**가 컨테이너 사용량 수집 → **metrics-server**가 집계 (교재의 Heapster는 폐기).
```bash
kubectl top node
kubectl -n dify top po --containers
```
- requests/limits는 **추측이 아니라 관측으로** 정한다 → Prometheus + Grafana로 장기 추세 확인.

---

## 4. 오토스케일링 (교재 p.165–176)

| 종류 | 무엇을 조절? | 기준 |
|---|---|---|
| **HPA** (Horizontal) | Pod **개수** | CPU/메모리 사용률, 사용자 정의·외부 메트릭 |
| **VPA** (Vertical) | Pod의 **requests/limits 크기** | 과거 사용량 |
| **Cluster Autoscaler** | **노드** 개수 | Pending Pod 존재 / 노드 저사용 |

### 4.1 HPA (p.166–171)

```
metrics-server ──▶ HPA 컨트롤러 (15초마다)
                     원하는 replicas = ceil( 현재 replicas × 현재 사용률 / 목표 사용률 )
                     └─▶ Deployment.spec.replicas 수정
```
- 사용률 = 실제 사용량 / **requests** → **requests가 없으면 HPA가 동작하지 않음!**
- 여러 메트릭이면 각각 계산해 **가장 큰 값** 채택 (p.168).

![HPA가 메트릭을 수집하고 Deployment를 스케일하는 구조](./images/p169.png)
*📖 교재 p.169 — HPA가 메트릭을 수집하고 Deployment를 스케일하는 구조*

![여러 메트릭 중 가장 큰 복제본 수 채택](./images/p168.png)
*📖 교재 p.168 — 여러 메트릭 중 가장 큰 복제본 수 채택*

#### 예제 7-2. Dify api HPA
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: dify-api
  namespace: dify
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: dify-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 70 }   # 교재: 100% 미만, 90% 넘지 않게
  behavior:                         # 교재의 upscale/downscale delay를 v2에서는 여기서 설정
    scaleUp:
      stabilizationWindowSeconds: 0
      policies: [ { type: Pods, value: 4, periodSeconds: 60 } ]
    scaleDown:
      stabilizationWindowSeconds: 300   # 5분간 낮아야 축소 (출렁임 방지)
      policies: [ { type: Percent, value: 50, periodSeconds: 60 } ]
```

#### Dify worker는 CPU로 스케일하는 게 맞을까? (p.171 사용자 정의 메트릭)
- worker는 Redis 큐에서 작업을 꺼내 처리 → **진짜 부하 지표는 "큐에 쌓인 작업 수"**.
- CPU 기준이면: 임베딩 API 응답을 기다리느라 CPU는 낮은데 큐는 수천 개 쌓이는 상황을 못 잡음.
- 해법: **External 메트릭** (Prometheus Adapter) 또는 **KEDA**의 Redis 스케일러 (`listLength` 기준).
- 메모리 기반 HPA는 주의 (p.171): 앱이 메모리를 반환하지 않으면 Pod를 늘려도 사용률이 안 내려가 **최대치까지 늘어남**.

#### Archestra
- Helm 값 `archestra.horizontalPodAutoscaler.enabled`로 HPA 생성. **web Pod만 스케일**합니다(worker는 `archestra.worker.replicaCount`로 별도 관리).
- 💬 스케일 아웃 시 함께 고려할 것: Pod가 늘면 **DB 커넥션도 늘어남** (Pod당 `ARCHESTRA_DATABASE_POOL_MAX` 기본 50). maxReplicas × 풀 크기 ≤ PostgreSQL `max_connections`인지 확인 → Archestra는 이를 `archestra.database.connectionBudget`으로 관리.

### 4.2 VPA (p.172)

![VPA 동작 원리](./images/p172.png)
*📖 교재 p.172 — VPA 동작 원리*
- 과거 사용량을 보고 적정 requests를 **추천**(또는 자동 적용 — Pod 재생성 필요).
- 같은 CPU/메모리 메트릭으로 **HPA와 동시에 쓰면 충돌** → VPA는 `updateMode: "Off"`(추천만)로 requests 산정에 활용하는 방식이 무난.

### 4.3 Cluster Autoscaler (p.173–174)

![Cluster Autoscaler: Pending Pod → 노드 그룹 확장](./images/p173.png)
*📖 교재 p.173 — Cluster Autoscaler: Pending Pod → 노드 그룹 확장*
- **Scale up**: 리소스 부족으로 **Pending** Pod가 있으면 노드 그룹에 노드 추가.
- **Scale down**: 노드의 requests 합이 일정 비율(기본 50%) 미만이고, 그 Pod들을 다른 곳으로 옮길 수 있으면 노드 제거.
- 옮길 수 없어 축소를 막는 Pod: 컨트롤러 없는 단독 Pod, 로컬 스토리지(emptyDir 등) 사용 Pod, PDB 위반, 어노테이션 `cluster-autoscaler.kubernetes.io/safe-to-evict: "false"`.
- 💬 Archestra MCP 서버 Pod는 유휴 시 정리(hibernation)되므로 → 사용량이 줄면 노드도 함께 줄어드는 구조와 잘 맞음.

### 4.4 PodDisruptionBudget (p.175)
노드 업그레이드(`kubectl drain`)나 CA 축소 같은 **자발적 중단** 때 최소 가용 Pod 수를 보장.
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: dify-api
  namespace: dify
spec:
  minAvailable: 2            # 또는 maxUnavailable: 1, 퍼센트 가능
  selector:
    matchLabels: { app: dify, component: api }
```
- Archestra Helm 차트에도 `pod-disruption-budget.yaml`이 포함되어 있음.
- ⚠️ replicas 1인 Deployment에 `minAvailable: 1` → **drain이 영원히 막힘.** (단일 PostgreSQL StatefulSet 주의)

---

## 5. 고급 스케줄링 (교재 p.177–192)

### 5.1 Taint & Toleration (p.177–181) – "이 노드에 오지 마"
- **Taint**(노드): `key=value:effect`
- **Toleration**(Pod): "그 Taint를 견딜 수 있음" = 배치 **허가증** (배치 **보장**은 아님!)

![노드의 Taint와 Pod의 Toleration](./images/p177.png)
*📖 교재 p.177 — 노드의 Taint와 Pod의 Toleration*

![Toleration이 있는 Pod만 Taint 노드에 배치](./images/p181.png)
*📖 교재 p.181 — Toleration이 있는 Pod만 Taint 노드에 배치*

| effect | 동작 |
|---|---|
| `NoSchedule` | Toleration 없는 Pod는 배치 안 함 |
| `PreferNoSchedule` | 가급적 배치 안 함 (soft) |
| `NoExecute` | 배치 안 함 + **이미 실행 중인 Pod도 퇴출** |

#### 예제 7-3. GPU 노드를 LLM 추론 전용으로
Dify에서 사내 로컬 LLM(vLLM, Ollama 등)을 모델 공급자로 연결하는 구성을 생각해 봅시다. 비싼 GPU 노드에 Dify web 같은 일반 Pod가 올라가면 낭비입니다.

```bash
kubectl taint node gpu-node-1 nvidia.com/gpu=present:NoSchedule
kubectl label node gpu-node-1 accelerator=nvidia-l40s
```
```yaml
# vLLM Deployment (Dify의 모델 공급자로 등록)
spec:
  template:
    spec:
      tolerations:
        - key: nvidia.com/gpu
          operator: Exists           # value 무관 (p.180)
          effect: NoSchedule
      nodeSelector:
        accelerator: nvidia-l40s     # Toleration만으론 GPU 노드로 "가라"가 아님 → 함께 지정
      containers:
        - name: vllm
          image: vllm/vllm-openai:latest
          resources:
            limits: { nvidia.com/gpu: 1 }   # 확장 리소스 (p.155)
```
> **Taint = 밀어내기, Affinity/nodeSelector = 끌어당기기.** 전용 노드는 **둘을 함께** 써야 완성됩니다.

#### 노드 장애와 NoExecute
노드가 NotReady가 되면 쿠버네티스가 자동으로 `node.kubernetes.io/unreachable:NoExecute` Taint를 붙이고, 기본 300초 후 Pod를 퇴출합니다. `tolerationSeconds`로 조절 가능.

### 5.2 Node Affinity (p.182–185) – "이런 노드로 가"
nodeSelector의 확장판. 연산자(In, NotIn, Exists, Gt, Lt)와 **hard/soft** 지원.

| 종류 | 필드 | 의미 |
|---|---|---|
| Hard | `requiredDuringSchedulingIgnoredDuringExecution` | 조건 불만족 시 **Pending** |
| Soft | `preferredDuringSchedulingIgnoredDuringExecution` + `weight`(1–100) | 가능하면 선호 |

![Node Affinity: hard(required) vs soft(preferred)](./images/p183.png)
*📖 교재 p.183 — Node Affinity: hard(required) vs soft(preferred)*

![weight로 노드 우선순위 정하기](./images/p185.png)
*📖 교재 p.185 — weight로 노드 우선순위 정하기*

```yaml
# Dify worker: 반드시 ai-apps 노드풀, 가능하면 고메모리 노드
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - { key: nodepool, operator: In, values: [ai-apps] }
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 80
        preference:
          matchExpressions:
            - { key: node.kubernetes.io/instance-type, operator: In, values: [r6i.2xlarge] }
```
> `IgnoredDuringExecution` = 이미 실행 중인 Pod는 노드 라벨이 바뀌어도 쫓아내지 않음.

### 5.3 Pod Affinity (p.186–189) – "저 Pod 근처로 가"
- 기존 Pod의 위치를 기준으로 배치. **`topologyKey`** 가 "근처"의 범위를 결정:
  - `kubernetes.io/hostname` → 같은 노드
  - `topology.kubernetes.io/zone` → 같은 AZ

![Pod Affinity: backend Pod가 있는 노드로 frontend 배치](./images/p187.png)
*📖 교재 p.187 — Pod Affinity: backend Pod가 있는 노드로 frontend 배치*

![topologyKey가 '근처'의 범위를 결정 (rack)](./images/p188.png)
*📖 교재 p.188 — topologyKey가 '근처'의 범위를 결정 (rack)*

![preferred Pod Affinity](./images/p189.png)
*📖 교재 p.189 — preferred Pod Affinity*
```yaml
# Dify api를 Redis와 같은 AZ에 (지연 시간·AZ 간 트래픽 비용 절감)
affinity:
  podAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 50
        podAffinityTerm:
          labelSelector:
            matchLabels: { component: redis }
          topologyKey: topology.kubernetes.io/zone
```

### 5.4 Pod Anti-Affinity (p.190–191) – "저 Pod와 떨어져"
#### 예제 7-4. Weaviate 복제본을 서로 다른 노드에

![Pod Anti-Affinity: 같은 라벨 Pod와 다른 노드로](./images/p191.png)
*📖 교재 p.191 — Pod Anti-Affinity: 같은 라벨 Pod와 다른 노드로*
같은 노드에 몰리면 노드 1대 장애로 벡터 DB 전체가 다운됩니다.
```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels: { app: dify, component: weaviate }
        topologyKey: kubernetes.io/hostname
```
- Hard로 걸면 **노드 수보다 replicas가 많을 때 Pending**. 무상태 api는 soft로, DB 복제본은 hard로.
- 현대적 대안: `topologySpreadConstraints` (AZ/노드에 **균등 분산**, `maxSkew`)
  ```yaml
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels: { app: dify, component: api }
  ```

---

## 6. 실습 (15분)

```bash
# 0) metrics-server 설치 (kind는 --kubelet-insecure-tls 필요)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deploy metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# 1) "dify-api" 대역 Deployment + requests (HPA 필수 조건)
kubectl -n dify create deployment dify-api-hpa --image=registry.k8s.io/hpa-example --port=80
kubectl -n dify set resources deploy/dify-api-hpa --requests=cpu=200m --limits=cpu=500m
kubectl -n dify expose deploy/dify-api-hpa --port=80
kubectl -n dify autoscale deploy/dify-api-hpa --cpu-percent=50 --min=1 --max=5

# 2) 부하 발생 (다른 터미널)
kubectl -n dify run load --rm -it --image=busybox:1.36 -- sh -c \
  "while true; do wget -q -O- http://dify-api-hpa; done"

# 3) 관찰 → 부하 중지 후 5분 뒤 축소 확인
kubectl -n dify get hpa dify-api-hpa -w
kubectl -n dify top po

# 4) QoS 확인
kubectl -n dify get po -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass

# 5) Taint / Toleration
NODE=$(kubectl get nodes -o name | grep worker | head -1 | cut -d/ -f2)
kubectl taint node $NODE dedicated=llm:NoSchedule
kubectl -n dify create deployment spread --image=nginx:alpine --replicas=4
kubectl -n dify get po -l app=spread -o wide        # taint 노드에는 배치되지 않음
kubectl taint node $NODE dedicated=llm:NoSchedule-   # taint 제거

# 6) Anti-Affinity: replicas를 노드 수보다 크게 → Pending 확인
#    (예제 7-4를 spread Deployment에 적용, labelSelector는 app=spread)
kubectl -n dify describe po <pending-pod> | tail -5  # "didn't match pod anti-affinity rules"

# 7) ResourceQuota 체험
kubectl -n archestra create quota mini --hard=pods=2
kubectl -n archestra create deployment q --image=nginx:alpine --replicas=3
kubectl -n archestra get rs -l app=q                  # DESIRED 3 / CURRENT 2
kubectl -n archestra describe rs -l app=q | grep -i quota
```

---

## 정리
- requests = 스케줄링·HPA 기준, limits = 실행 중 상한. 메모리 초과는 OOMKill, CPU 초과는 스로틀링.
- QoS: BestEffort < Burstable < Guaranteed. 중요한 DB는 Guaranteed.
- ResourceQuota는 LimitRange와 짝으로 — 멀티테넌트·MCP Pod 폭증 방지.
- HPA는 requests가 있어야 동작. 큐 기반 워커(Dify worker)는 큐 길이로 스케일하는 게 적합.
- 스케일 아웃 시 DB 커넥션 총량도 함께 계산 (Archestra connectionBudget).
- PDB로 drain/축소 중 가용성 보장. replicas 1에 minAvailable 1은 금지.
- Taint는 밀어내고 Affinity는 끌어당긴다. 전용 노드 = Taint + nodeSelector/Affinity. 복제본 분산 = Anti-Affinity / topologySpread.

## 퀴즈
1. Dify api에 HPA를 걸었는데 `TARGETS`가 `<unknown>/70%`로 표시된다. 가능한 원인 두 가지는?
2. 노드 CPU 사용률은 20%인데 새 Pod가 `Insufficient cpu`로 Pending이다. 왜?
3. GPU 노드에 Taint만 걸고 vLLM에 Toleration만 넣었더니 vLLM이 일반 노드에 배치됐다. 왜?
4. Weaviate replicas 3, 노드 2대, hard Anti-Affinity(hostname)이면?

<details><summary>정답</summary>

1. 대상 Pod에 CPU requests가 없음 / metrics-server가 설치·동작하지 않음.
2. 스케줄러는 실제 사용량이 아니라 requests 합계로 판단하기 때문 (requests가 과대 설정됨).
3. Toleration은 "갈 수 있다"는 허가일 뿐 "가라"는 지시가 아님. nodeSelector/Node Affinity를 함께 지정해야 함.
4. 2개는 각 노드에 배치, 1개는 Pending.
</details>

---

## 🎓 전체 과정 마무리 – Dify 한 장 요약

```
                      Ingress (Day3, TLS Secret Day5)
                         │ /api,/v1 → api      / → web
        ┌────────────────┼─────────────────────────────┐
        ▼                ▼                             │
  Deployment api (Day2)  Deployment web                │
  + HPA·PDB (Day7)        │                            │
  + ConfigMap/Secret(Day5)│                            │
  + Readiness /health(Day3)                            │
        │ Service DNS (Day3)                           │
        ├──▶ Deployment sandbox ── NetworkPolicy(Day6) ──▶ ssrf-proxy ──▶ 인터넷
        ├──▶ StatefulSet postgres + PVC (Day4) ◀── CronJob 백업 (Day2)
        ├──▶ StatefulSet weaviate + Headless + Anti-Affinity (Day3,4,7)
        └──▶ Redis ◀── Deployment worker (큐 기반 스케일, Day7)
  Job: DB 마이그레이션 (Day2)        DaemonSet: 로그 수집 (Day2)
```

```
  Archestra: Deployment archestra-platform (web) + archestra-worker
     ├─ ServiceAccount + Role (Day5) ──▶ API 서버 ──▶ MCP 서버 Pod 생성 (Day6 흐름)
     │      MCP Pod: restricted PSA, drop ALL, 토큰 미마운트 (Day6)
     │      LimitRange·ResourceQuota로 폭증 방지 (Day7)
     ├─ <release>-auth Secret (Day5),  /ready Readiness (Day3)
     └─ PostgreSQL StatefulSet / 외부 관리형 DB via ExternalName (Day3,4)
```

### 다음 단계 추천
- 공식 Helm 차트로 Dify / Archestra를 실제 설치하고, `helm template` 결과물을 오늘 배운 리소스 단위로 읽어 보기
- Operator 패턴 (CloudNativePG, KEDA)
- GitOps (Argo CD) – Day 5의 `existingSecret` 이슈를 직접 경험해 보기
- 관측성: Prometheus, Grafana, OpenTelemetry
