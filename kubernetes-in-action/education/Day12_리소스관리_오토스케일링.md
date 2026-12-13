# Day 12. 리소스 관리와 오토스케일링

> 책 범위: 14장 Managing pods' computational resources / 15장 Automatic scaling of pods and cluster nodes
> 실습 코드: `../Chapter14/`, `../Chapter15/` (이 `education` 폴더 기준 경로)

## 학습 목표
1. requests와 limits의 차이, 그리고 스케줄링·실행에 미치는 영향을 설명할 수 있다.
2. QoS 클래스(BestEffort, Burstable, Guaranteed)를 구분하고, 메모리 부족 시 어떤 Pod가 먼저 죽는지 안다.
3. LimitRange와 ResourceQuota로 네임스페이스의 자원 사용을 관리할 수 있다.
4. HPA로 부하에 따라 Pod 수를 자동 조정할 수 있다.
5. VPA와 Cluster Autoscaler의 역할을 안다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 11 복습 |
| 0:05–0:25 | requests, limits, 스케줄링, 초과 시 동작 |
| 0:25–0:35 | QoS 클래스 |
| 0:35–0:45 | LimitRange, ResourceQuota, 모니터링 |
| 0:45–0:50 | 휴식 |
| 0:50–1:05 | HPA, VPA, Cluster Autoscaler |
| 1:05–1:25 | 실습: HPA 부하 테스트 |
| 1:25–1:30 | 정리 & 퀴즈 |

---

## 1. requests: 최소 보장량 (14.1절)

```yaml
# Chapter14/requests-pod.yaml (일부)
containers:
- image: busybox
  command: ["dd", "if=/dev/zero", "of=/dev/null"]
  name: main
  resources:
    requests:
      cpu: 200m       # 0.2 코어 (1000m = 1코어)
      memory: 10Mi
```

### 1.1 스케줄링에 미치는 영향
스케줄러는 **실제 사용량이 아니라 requests의 합**만 봅니다. 노드의 할당 가능량 − 이미 배치된 Pod들의 requests 합 ≥ 새 Pod의 requests 여야 배치합니다.

![그림 14.1](./images/fig14_01.png)
*📖 Kubernetes in Action 그림 14.1 (p.407) — 스케줄러는 실제 사용량이 아니라 requests만 본다: 실제 CPU가 남아 있어도 requests가 다 찼으면 Pod D는 배치되지 않는다*

```bash
kubectl describe node <노드>    # Allocatable, Allocated resources 확인
```
- 어느 노드에도 자리가 없으면 Pod는 `Pending` (이벤트: `Insufficient cpu`).

### 1.2 CPU 나누기
남는 CPU 시간은 **requests 비율대로** 나눠 씁니다.

![그림 14.2](./images/fig14_02.png)
*📖 Kubernetes in Action 그림 14.2 (p.411) — Pod A(200m)와 Pod B(1000m)는 1:5 비율로 요청했으므로, 남는 CPU도 1:5로 나눠 쓴다*

---

## 2. limits: 최대 사용량 (14.2절)

```yaml
# Chapter14/limited-pod.yaml (일부)
resources:
  limits:
    cpu: 1
    memory: 20Mi
# requests를 안 쓰면 limits와 같은 값으로 설정됨
```

- requests 합은 노드 용량을 넘을 수 없지만, **limits 합은 노드 용량을 넘어도 됩니다 (오버커밋).**

![그림 14.3](./images/fig14_03.png)
*📖 Kubernetes in Action 그림 14.3 (p.413) — 노드에 있는 모든 Pod의 limits 합은 노드 용량의 100%를 넘을 수 있다*

### 2.1 한계를 넘으면
| 자원 | 초과 시 |
|---|---|
| **CPU** | 압축 가능(compressible) → **스로틀링**(느려질 뿐, 죽지 않음) |
| **메모리** | 압축 불가 → **OOMKilled** (컨테이너 강제 종료 후 재시작, 반복되면 CrashLoopBackOff) |

### 2.2 컨테이너는 노드 전체를 본다 (주의!)
- 컨테이너 안에서 `top`, `free` 는 limits가 아니라 **노드 전체**의 CPU·메모리를 보여 줍니다.
- 그래서 Java(구버전 JVM)처럼 노드 메모리 기준으로 힙을 잡으면 OOMKilled 됩니다. 최신 JVM은 컨테이너 limits를 인식합니다.
- CPU 코어 수도 노드 전체가 보입니다 → 스레드 수를 코어 수로 정하는 앱 주의. Downward API(Day 7)로 limits를 전달하세요.

---

## 3. QoS 클래스 (14.3절)
메모리가 부족해지면 **어느 Pod를 먼저 죽일지** 결정하는 기준입니다. requests/limits 설정으로 자동 결정됩니다.

![그림 14.4](./images/fig14_04.png)
*📖 Kubernetes in Action 그림 14.4 (p.418) — requests·limits 설정에 따른 QoS: 둘 다 없음 → BestEffort, requests < limits → Burstable, requests = limits → Guaranteed*

| QoS | 조건 | 죽는 순서 |
|---|---|---|
| **BestEffort** | requests·limits 모두 없음 | 1순위 |
| **Burstable** | 그 외 | 2순위 |
| **Guaranteed** | 모든 컨테이너의 CPU·메모리 requests = limits | 마지막 |

![그림 14.5](./images/fig14_05.png)
*📖 Kubernetes in Action 그림 14.5 (p.420) — 어떤 Pod가 먼저 죽나: BestEffort → Burstable(요청 대비 사용률이 높은 것부터) → Guaranteed*

> 같은 QoS 끼리는 **requests 대비 실제 사용 비율**이 높은 Pod가 먼저 죽습니다.

```bash
kubectl get po <pod> -o jsonpath='{.status.qosClass}'
```

---

## 4. LimitRange: 기본값과 최소·최대 (14.4절)
개발자가 requests/limits를 깜빡하면 BestEffort가 됩니다. LimitRange로 **네임스페이스의 기본값과 허용 범위**를 정합니다.

![그림 14.6](./images/fig14_06.png)
*📖 Kubernetes in Action 그림 14.6 (p.421) — LimitRange는 API 서버의 승인 제어 단계에서 쓰인다: 범위를 벗어난 Pod A는 거부, 값이 없는 Pod B에는 기본값을 채운다*

```yaml
# Chapter14/limits.yaml (일부)
apiVersion: v1
kind: LimitRange
metadata:
  name: example
spec:
  limits:
  - type: Container
    defaultRequest: {cpu: 100m, memory: 10Mi}   # requests 기본값
    default:        {cpu: 200m, memory: 100Mi}  # limits 기본값
    min:            {cpu: 50m,  memory: 5Mi}
    max:            {cpu: 1,    memory: 1Gi}
    maxLimitRequestRatio: {cpu: 4, memory: 10}
  - type: PersistentVolumeClaim
    min: {storage: 1Gi}
    max: {storage: 10Gi}
```
> LimitRange는 **Pod 생성 시점**에만 검사합니다. 이미 있는 Pod는 영향 없음.

## 5. ResourceQuota: 네임스페이스 총량 제한 (14.5절)

![그림 14.7](./images/fig14_07.png)
*📖 Kubernetes in Action 그림 14.7 (p.426) — LimitRange는 Pod 하나하나에, ResourceQuota는 네임스페이스의 모든 Pod 합계에 적용된다*

```yaml
# Chapter14/quota-cpu-memory.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: cpu-and-mem
spec:
  hard:
    requests.cpu: 400m
    requests.memory: 200Mi
    limits.cpu: 600m
    limits.memory: 500Mi
```
- 그 외 제한: `requests.storage`, `persistentvolumeclaims`, `pods`, `services`, `configmaps` 등 **객체 개수**.
- ⚠️ CPU/메모리 쿼터가 있는 네임스페이스에서는 Pod마다 requests/limits가 **반드시** 있어야 합니다 (없으면 거부) → 그래서 LimitRange와 함께 씁니다.
```bash
kubectl describe quota
```

## 6. 자원 사용량 모니터링 (14.6절)
책은 cAdvisor(Kubelet 내장) → **Heapster** → InfluxDB/Grafana 구성을 설명합니다.

![그림 14.8](./images/fig14_08.png)
*📖 Kubernetes in Action 그림 14.8 (p.430) — 각 노드의 cAdvisor가 컨테이너 지표를 모으고, Heapster가 모든 노드에서 수집한다*

![그림 14.9](./images/fig14_09.png)
*📖 Kubernetes in Action 그림 14.9 (p.433) — Grafana 대시보드: 클러스터 전체의 CPU 사용량*

![그림 14.10](./images/fig14_10.png)
*📖 Kubernetes in Action 그림 14.10 (p.435) — Pod의 CPU·메모리 사용량 그래프: 실제 사용량과 requests·limits를 비교해 적정값을 찾는다*

> ⚠️ 최신 버전: Heapster는 폐기되었습니다. 지금은 **metrics-server**(`kubectl top`, HPA용) + **Prometheus/Grafana**(장기 저장·대시보드)를 씁니다.
```bash
kubectl top node
kubectl top pod --containers
```

> 💡 requests를 정하는 법: 실제 사용량 그래프를 보고 **평소 사용량보다 약간 높게**. 너무 높으면 자원 낭비(아무도 못 씀), 너무 낮으면 노드 과밀로 성능 저하·OOM.

---

## 7. Horizontal Pod Autoscaler: Pod 개수 자동 조정 (15.1절)

### 7.1 동작 과정
1. 대상(Deployment 등)의 Pod 지표를 가져온다.
2. 목표값에 맞추려면 Pod가 몇 개 필요한지 계산한다.
3. 대상의 `replicas` 를 바꾼다.

![그림 15.1](./images/fig15_01.png)
*📖 Kubernetes in Action 그림 15.1 (p.438) — 지표 흐름: Pod → cAdvisor → (Heapster, 현재는 metrics-server) → HPA*

**계산식**: `필요 Pod 수 = ceil(현재 지표 합 / 목표값)`. 지표가 여러 개면 **가장 큰 값**.

![그림 15.2](./images/fig15_02.png)
*📖 Kubernetes in Action 그림 15.2 (p.440) — CPU (60+90+50)/50 = 4개, QPS (15+30+12)/20 = 3개 → 둘 중 큰 4개*

![그림 15.3](./images/fig15_03.png)
*📖 Kubernetes in Action 그림 15.3 (p.440) — HPA는 대상 리소스의 Scale 서브리소스만 수정한다 (Deployment, ReplicaSet, StatefulSet 모두 가능)*

![그림 15.4](./images/fig15_04.png)
*📖 Kubernetes in Action 그림 15.4 (p.441) — HPA가 지표를 얻어 Deployment의 replicas를 조정하는 전체 흐름*

### 7.2 CPU 기준 HPA
⚠️ CPU 사용률은 **requests 대비 %** 입니다. requests가 없으면 HPA가 동작하지 않습니다.

```bash
kubectl autoscale deployment kubia --cpu-percent=30 --min=1 --max=5
```
```yaml
# ⚠️ 최신 버전: autoscaling/v2
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: kubia
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: kubia
  minReplicas: 1
  maxReplicas: 5
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 30
  behavior:                         # 스케일 속도 조절 (v2)
    scaleDown:
      stabilizationWindowSeconds: 300
```

- 한 번에 늘릴 수 있는 양에 제한이 있고, **줄일 때는 천천히**(기본 5분 안정화) 줄입니다 → 출렁임 방지.
- 메모리 기준 HPA는 주의: 메모리는 Pod를 늘려도 줄지 않는 앱이 많습니다.
- 사용자 정의 지표(QPS 등)는 Prometheus Adapter 같은 custom metrics API가 필요합니다.
- `replicas: 0` 으로 줄이기(idling)는 기본 HPA로 불가 (KEDA 같은 도구 사용).

## 8. Vertical Pod Autoscaler (15.2절)
Pod 개수가 아니라 **requests 값을 자동 조정**합니다. 책 시절에는 개발 중이었고, 현재는 별도 설치하는 애드온(VPA)으로 쓸 수 있습니다. 기존 Pod를 재생성하면서 값을 바꿉니다. (최신 버전에는 Pod를 재시작하지 않고 자원을 바꾸는 in-place resize 기능도 있습니다.)

## 9. Cluster Autoscaler: 노드 개수 자동 조정 (15.3절)

![그림 15.5](./images/fig15_05.png)
*📖 Kubernetes in Action 그림 15.5 (p.453) — 1) 스케줄할 수 없는 Pod 발견 → 2) 그 Pod가 들어갈 노드 그룹 선택 → 3) 그 그룹에 노드 추가*

- **늘리기**: 자원 부족으로 `Pending` 인 Pod가 있으면 클라우드에 노드 추가 요청.
- **줄이기**: 노드의 requests 사용률이 낮고, 그 노드의 Pod를 다른 노드로 옮길 수 있으면 노드 제거.
- 노드를 줄일 때 서비스 중단을 막으려면 **PodDisruptionBudget**:
```bash
kubectl create pdb kubia-pdb --selector=app=kubia --min-available=2
```
- 수동 노드 정비: `kubectl cordon <노드>`(새 Pod 배치 금지), `kubectl drain <노드> --ignore-daemonsets`(Pod 옮기기, PDB 준수).

---

## 10. 실습 (20분)

```bash
cd ..                          # education 폴더에서 시작 → 예제 코드 루트

# 0) metrics-server 설치 (kind는 --kubelet-insecure-tls 필요)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
# minikube: minikube addons enable metrics-server
kubectl top node                                  # 1분쯤 후 값이 나오면 준비 완료

# 1) requests와 스케줄링
kubectl describe node <워커노드> | grep -A8 "Allocated resources"
kubectl run requests-pod-big --image=busybox --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"main","image":"busybox","command":["sleep","9999"],"resources":{"requests":{"cpu":"100"}}}]}}'
kubectl get po requests-pod-big                   # Pending
kubectl describe po requests-pod-big | tail -3    # Insufficient cpu
kubectl delete po requests-pod-big

# 2) 메모리 limits 초과 → OOMKilled (limits 10Mi인데 1.5GB를 쓰려는 앱)
kubectl apply -f Chapter14/memoryhog.yaml
kubectl get po memoryhog -w                        # OOMKilled → CrashLoopBackOff (Ctrl+C)
kubectl describe po memoryhog | grep -A3 "Last State"
kubectl delete po memoryhog

# 3) QoS 확인
kubectl apply -f Chapter14/qos-guaranteed.yaml -f Chapter14/qos-burstable.yaml -f Chapter14/qos-besteffort.yaml
kubectl get po -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
kubectl delete po qos-guaranteed qos-burstable qos-besteffort

# 4) LimitRange + ResourceQuota
kubectl create ns quota-test
kubectl apply -f Chapter14/limits.yaml -n quota-test
kubectl apply -f Chapter14/quota-cpu-memory.yaml -n quota-test
kubectl run nolimit --image=busybox -n quota-test -- sleep 9999
kubectl get po nolimit -n quota-test -o jsonpath='{.spec.containers[0].resources}'; echo   # 기본값이 채워짐
kubectl describe quota -n quota-test
kubectl delete ns quota-test

# 5) HPA
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubia
spec:
  replicas: 3
  selector:
    matchLabels: {app: kubia}
  template:
    metadata:
      labels: {app: kubia}
    spec:
      containers:
      - image: luksa/kubia:v1
        name: nodejs
        resources:
          requests:
            cpu: 100m
EOF
kubectl expose deployment kubia --port=80 --target-port=8080
kubectl autoscale deployment kubia --cpu-percent=30 --min=1 --max=5
kubectl get hpa -w                                 # 몇 분 뒤 부하가 없어 1개로 줄어듦 (터미널 A)
# 터미널 B: 부하 생성 (Chapter15/run-load-generator.sh)
kubectl run -it --rm --restart=Never loadgenerator --image=busybox -- \
  sh -c "while true; do wget -O - -q http://kubia.default; done"
# A에서 TARGETS 증가 → REPLICAS 증가 관찰, B를 Ctrl+C로 멈추면 5분 뒤 다시 감소
kubectl describe hpa kubia                         # 이벤트: New size: 4; reason: cpu resource utilization above target

# 정리
kubectl delete hpa kubia; kubectl delete deployment kubia; kubectl delete svc kubia; kubectl delete po --all
```

---

## 정리
- **requests** = 보장량, 스케줄링 기준 / **limits** = 상한. CPU 초과 → 스로틀, 메모리 초과 → OOMKilled.
- QoS: BestEffort → Burstable → Guaranteed 순으로 먼저 죽는다.
- **LimitRange**(Pod·컨테이너별 기본값/범위), **ResourceQuota**(네임스페이스 총량).
- 모니터링: metrics-server(`kubectl top`) + Prometheus/Grafana. (Heapster 폐기)
- **HPA**: requests 대비 사용률로 Pod 수 조정 (autoscaling/v2). **VPA**: requests 조정. **Cluster Autoscaler**: 노드 수 조정. **PDB**: 자발적 중단 시 최소 가용 수 보장.

## 퀴즈
1. 노드의 실제 CPU 사용률이 20%인데 새 Pod가 Pending이다. 가능한 이유는?
2. CPU limits를 넘으면? 메모리 limits를 넘으면?
3. requests = limits 로 설정한 Pod의 QoS는?
4. requests가 없는 Deployment에 CPU 기준 HPA를 걸면?
5. CPU 사용률 목표 50%, Pod 3개의 사용률이 80%, 70%, 60%이면 HPA가 원하는 Pod 수는?

<details><summary>정답</summary>

1. 스케줄러는 실제 사용량이 아니라 requests 합으로 판단한다. requests가 이미 다 찼다.
2. CPU: 스로틀링(느려짐). 메모리: OOMKilled(컨테이너 종료 후 재시작).
3. Guaranteed (모든 컨테이너의 CPU·메모리가 그래야 함).
4. 사용률을 계산할 수 없어 동작하지 않는다.
5. (80+70+60)/50 = 4.2 → 올림해서 5개.
</details>

## 다음 시간 예고
Pod를 특정 노드에 모으거나 떼어 놓는 **고급 스케줄링**과, 쿠버네티스에 잘 맞는 **앱 개발 모범 사례**를 배웁니다.
