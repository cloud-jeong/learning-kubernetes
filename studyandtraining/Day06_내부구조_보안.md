# Day 6. 쿠버네티스 내부 구조 & 노드·네트워크 보안

> 교재 범위: Understanding k8s internal (PDF p.118–130), 클러스터 노드와 네트워크 보안 (p.139–152)
> 예제: Dify api Deployment가 Pod가 되기까지의 흐름, Dify sandbox 보안 강화 / Archestra MCP 서버 Pod 격리, NetworkPolicy

## 학습 목표
1. Control Plane 구성요소(etcd, API 서버, 스케줄러, 컨트롤러 매니저)와 노드 구성요소(kubelet, kube-proxy)의 역할을 설명할 수 있다.
2. `kubectl apply`부터 컨테이너 실행까지의 흐름을 단계별로 설명할 수 있다.
3. Service가 내부적으로 어떻게 구현되는지(kube-proxy, iptables) 설명할 수 있다.
4. SecurityContext와 Pod Security Admission으로 컨테이너 권한을 제한할 수 있다.
5. NetworkPolicy로 Pod 간 통신을 제한할 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 5 복습 |
| 0:05–0:15 | 아키텍처 개요, HA 구성 |
| 0:15–0:35 | Pod 생성 흐름, etcd, API 서버, 스케줄러, 컨트롤러 매니저 |
| 0:35–0:45 | Pod 네트워크, Service 내부 구현 |
| 0:45–0:50 | 휴식 |
| 0:50–1:05 | 호스트 네임스페이스, SecurityContext, Pod Security Admission |
| 1:05–1:12 | NetworkPolicy |
| 1:12–1:27 | 실습 |
| 1:27–1:30 | 정리 |

---

## 1. 아키텍처 (교재 p.119–122)

쿠버네티스는 Google 내부 시스템 **Borg**의 경험에서 나왔습니다(p.119).

![Borg 아키텍처 (쿠버네티스의 원형)](./images/p119.png)
*📖 교재 p.119 — Borg 아키텍처 (쿠버네티스의 원형)*

```
┌──────────────────── Control Plane ────────────────────┐
│  kube-apiserver  ◀──▶  etcd                            │
│      ▲   ▲   ▲                                         │
│      │   │   └── kube-scheduler                        │
│      │   └────── kube-controller-manager               │
└──────┼────────────────────────────────────────────────┘
       │ (watch / update)
┌──────┴──── Worker Node ─────┐  ┌──── Worker Node ────┐
│ kubelet ── containerd        │  │ kubelet ── ...      │
│ kube-proxy                   │  │ kube-proxy          │
│ [dify-api] [dify-worker]     │  │ [archestra-platform]│
└──────────────────────────────┘  └─────────────────────┘
```

> 핵심 원칙: **모든 구성요소는 API 서버하고만 대화한다.** etcd에 직접 접근하는 것은 API 서버뿐 (p.124).

![쿠버네티스 아키텍처: Control Plane + Worker Node](./images/p120.png)
*📖 교재 p.120 — 쿠버네티스 아키텍처: Control Plane + Worker Node*

### HA 구성 (p.121)

![HA 구성: API 서버는 모두 활성, 스케줄러·컨트롤러는 리더 1개만](./images/p121.png)
*📖 교재 p.121 — HA 구성: API 서버는 모두 활성, 스케줄러·컨트롤러는 리더 1개만*
- API 서버: **상태가 없으므로** 여러 개를 동시에 활성화 (LB 뒤에).
- 스케줄러·컨트롤러 매니저: 여러 개 띄우지만 **리더 1개만 활성**, 나머지는 대기 (리더 선출).
  ```bash
  kubectl -n kube-system get lease kube-controller-manager -o yaml   # holderIdentity = 현재 리더
  kubectl -n kube-system get lease kube-scheduler -o yaml
  ```
  (교재의 Endpoints 어노테이션 방식은 현재 **Lease** 리소스로 변경)
- etcd: **홀수(3, 5, 7)** 개. 과반(quorum)이 살아 있어야 쓰기 가능 (p.125).
  - 3대 → 1대 장애 허용, 5대 → 2대 장애 허용. 4대는 3대와 장애 허용 수가 같아 이득 없음.

![etcd split-brain: 과반을 가진 쪽만 쓰기 가능](./images/p125.png)
*📖 교재 p.125 — etcd split-brain: 과반을 가진 쪽만 쓰기 가능*

> 💬 응용 개념: 리더 선출은 앱에서도 씁니다. Dify의 Celery **beat**처럼 "딱 하나만 실행돼야 하는" 프로세스를 여러 개 띄우고 싶다면 Lease 기반 리더 선출을 사용할 수 있습니다.

```bash
kubectl get --raw='/readyz?verbose'                 # componentstatuses 대체
kubectl get po -n kube-system -o wide --sort-by=.spec.nodeName
```

---

## 2. `kubectl apply -f dify-api.yaml` 이후 벌어지는 일 (교재 p.123)

```
 ① kubectl ──POST Deployment──▶ API 서버
 ② API 서버: 인증 → 인가(RBAC) → Admission(검증/수정) → etcd 저장
 ③ Deployment 컨트롤러 (watch) : "Deployment 생겼네" → ReplicaSet 생성
 ④ ReplicaSet 컨트롤러 (watch) : "Pod 0/3" → Pod 3개 생성 (nodeName 비어 있음)
 ⑤ 스케줄러 (watch)            : "nodeName 없는 Pod" → 노드 선택 → Pod.spec.nodeName 업데이트
 ⑥ 해당 노드의 kubelet (watch) : "내 노드에 배정된 Pod" → containerd로 이미지 pull, 컨테이너 실행
 ⑦ kubelet                    : Pod status(Running, IP, Ready) → API 서버 → etcd
 ⑧ Endpoint 컨트롤러          : Ready된 Pod IP를 dify-api Service의 EndpointSlice에 추가
 ⑨ 각 노드 kube-proxy         : iptables/IPVS 규칙 갱신 → 이제 트래픽 수신
```

> 아무도 서로에게 "명령"하지 않습니다. 각자 API 서버를 **watch**하다가 자기 일을 할 뿐 → 느슨한 결합, 장애에 강함.

![Pod 생성 흐름 (sequence diagram)](./images/p123.png)
*📖 교재 p.123 — Pod 생성 흐름 (sequence diagram)*

```bash
# 흐름을 이벤트로 직접 관찰
kubectl -n dify get events --sort-by=.lastTimestamp -w
# Scheduled → Pulling → Pulled → Created → Started 순서 확인
```

### 2.1 etcd (p.124–125)
- 분산 key-value 저장소. 모든 리소스가 `/registry/<리소스>/<ns>/<이름>` 키로 저장.
  ```bash
  # control-plane 노드에서 (kind: docker exec -it k8s-edu-control-plane sh)
  ETCDCTL_API=3 etcdctl --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key \
    get /registry/deployments/dify --prefix --keys-only
  ```
- 💬 Day 5 연결: `get /registry/secrets/dify/dify-secret` 하면 **etcd 암호화를 안 했을 경우 비밀번호가 그대로 보임** → etcd 백업 파일도 민감 정보!

### 2.2 API 서버 (p.126)

![API 서버 요청 처리: 인증 → 인가 → Admission → etcd](./images/p126.png)
*📖 교재 p.126 — API 서버 요청 처리: 인증 → 인가 → Admission → etcd*
요청 처리 파이프라인:
1. **인증** (누구? — 인증서, 토큰, OIDC)
2. **인가** (권한? — RBAC, Day 5)
3. **Admission Control** (요청 검증·수정)
   - 예: `ResourceQuota`(ns 총량 초과 거부, Day 7), `LimitRange`(기본 requests 주입), `ServiceAccount`(SA 토큰 자동 마운트), **PodSecurity**(아래 4절)
4. etcd 저장 → watch 중인 클라이언트들에게 알림

### 2.3 스케줄러 (p.127)

![스케줄러: 가능한 노드 필터링 → 우선순위로 최적 노드 선택](./images/p127.png)
*📖 교재 p.127 — 스케줄러: 가능한 노드 필터링 → 우선순위로 최적 노드 선택*
1. **필터링**: 이 Pod를 놓을 수 있는 노드만 남김 (리소스 여유, nodeSelector, Taint, Affinity…)
2. **점수 매기기**: 남은 노드에 우선순위 점수 → 최고점 노드 선택 (동점이면 분산)

> 예: Archestra MCP 서버 Pod가 `Pending`이면 → `kubectl describe po`의 Events에 "0/3 nodes are available: 3 Insufficient memory" 같은 **필터링 실패 이유**가 나옵니다. (Day 7)

### 2.4 컨트롤러 매니저 (p.128)

![컨트롤러는 API 서버를 watch하며 리소스를 생성·수정](./images/p128.png)
*📖 교재 p.128 — 컨트롤러는 API 서버를 watch하며 리소스를 생성·수정*
Deployment, ReplicaSet, DaemonSet, Job, StatefulSet, Node, Service, Endpoint, Namespace, PV 컨트롤러 등이 **한 프로세스 안에** 들어 있음. 모두 "watch → 원하는 상태와 비교 → 조치" 루프.

> 💬 Archestra 오케스트레이터도 사실상 **사용자 정의 컨트롤러**: DB에 저장된 "이 MCP 서버가 필요하다"는 원하는 상태를 보고 MCP Pod를 만들고, 일정 시간(기본 30분) 사용이 없으면 정리합니다.

---

## 3. 네트워크 내부 (교재 p.129–130)

### 3.1 Pod 간 네트워킹
- 요구사항: **Pod 간 통신에 NAT 없음** (출발지/목적지 IP가 그대로 유지).
- 구현은 **CNI 플러그인** 담당: Calico, Cilium, Flannel, Weave…

![노드 간 Pod 네트워킹 (veth, bridge)](./images/p129.png)
*📖 교재 p.129 — 노드 간 Pod 네트워킹 (veth, bridge)*
- NetworkPolicy 지원 여부도 CNI에 달려 있음 (Flannel 단독은 미지원).

### 3.2 Service 구현 – kube-proxy
1. Service 생성 → 모든 노드의 kube-proxy가 watch로 감지
2. kube-proxy가 **iptables(또는 IPVS/eBPF) 규칙** 설치: "목적지가 `10.96.12.34:8194`(dify-sandbox ClusterIP)면 → sandbox Pod IP 중 하나로 DNAT"
3. EndpointSlice가 바뀔 때마다 규칙 갱신

```
dify-api Pod ──▶ 10.96.12.34:8194 (가상 IP, 어떤 인터페이스에도 없음)
                     │ 노드 커널의 iptables가 패킷 목적지를 변환
                     ▼
               10.244.2.3:8194 (sandbox Pod)
```
> 그래서 **ClusterIP는 ping이 안 됨** — ICMP 규칙이 없는 가상 IP이기 때문.

![kube-proxy가 iptables로 Service IP → Pod IP 변환](./images/p130.png)
*📖 교재 p.130 — kube-proxy가 iptables로 Service IP → Pod IP 변환*

```bash
# kind 노드에서 규칙 직접 보기
docker exec k8s-edu-worker iptables -t nat -L KUBE-SERVICES -n | grep dify
```

---

## 4. 노드 보안 – Pod가 노드에 미치는 영향 제한 (교재 p.139–148)

### 4.1 호스트 네임스페이스 사용 (p.140–141)
Day 1에서 Pod는 자기만의 리눅스 네임스페이스(PID, Network, IPC, UTS, Mount, User)를 가진다고 했습니다. 이를 **노드와 공유**하게 하는 옵션:

| 옵션 | 의미 | 정당한 용도 | 위험 |
|---|---|---|---|
| `hostNetwork: true` | 노드 네트워크 사용 (Pod IP 없음) | CNI, kube-proxy, ingress 일부 | 노드의 모든 포트·인터페이스 접근 |
| `hostPort` | 컨테이너 포트를 노드 포트에 직접 바인딩 | – | 노드당 1개만 배치 가능 |
| `hostPID: true` | 노드의 모든 프로세스가 보임 | 모니터링 에이전트 | 다른 Pod 프로세스 엿보기·kill |
| `hostIPC: true` | 노드 IPC 공유 | – | 공유 메모리 접근 |

> 일반 앱(Dify, Archestra)은 **전부 false**여야 합니다.

![hostNetwork: true – Pod가 노드의 네트워크를 그대로 사용](./images/p140.png)
*📖 교재 p.140 — hostNetwork: true – Pod가 노드의 네트워크를 그대로 사용*

![hostPort vs NodePort](./images/p141.png)
*📖 교재 p.141 — hostPort vs NodePort*

### 4.2 SecurityContext (p.142–144)
Pod 수준(기본값) 또는 컨테이너 수준(덮어쓰기)으로 설정.

| 설정 | 의미 |
|---|---|
| `runAsUser` / `runAsGroup` | 실행 UID/GID 지정 |
| `runAsNonRoot: true` | root(UID 0)로 실행하려 하면 **기동 거부** |
| `privileged: true` | 노드의 모든 장치 접근 → 사실상 노드 root. ❌ |
| `allowPrivilegeEscalation: false` | setuid 등으로 권한 상승 금지 |
| `capabilities.drop / add` | 리눅스 커널 기능 단위 제어 (`NET_ADMIN`, `SYS_TIME`… `CAP_` 접두어 제외) |
| `readOnlyRootFilesystem: true` | 컨테이너 파일시스템 쓰기 금지 (쓸 곳은 emptyDir로) |
| `fsGroup` (Pod 수준) | 마운트된 볼륨 파일의 그룹 → 다른 UID 컨테이너끼리 볼륨 공유 |
| `seccompProfile` | 허용 시스템 콜 제한 |

![securityContext.runAsUser](./images/p143.png)
*📖 교재 p.143 — securityContext.runAsUser*

![fsGroup / supplementalGroups로 다른 UID 컨테이너 간 볼륨 공유](./images/p144.png)
*📖 교재 p.144 — fsGroup / supplementalGroups로 다른 UID 컨테이너 간 볼륨 공유*

#### 예제 6-1. Archestra MCP 서버 Pod 보안 강화 (외부/서드파티 코드 실행)
MCP 서버는 Archestra 사용자가 등록한 **서드파티 코드**입니다. 신뢰할 수 없는 코드를 돌리는 Pod는 최대한 가둬야 합니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mcp-server-github
  namespace: archestra
  labels: { app.kubernetes.io/component: mcp-server }
spec:
  automountServiceAccountToken: false          # Day 5
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    fsGroup: 10001
    seccompProfile: { type: RuntimeDefault }
  containers:
    - name: mcp
      image: ghcr.io/archestra-ai/mcp-server-base:<version>
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities: { drop: ["ALL"] }
      resources:                               # Archestra 기본값 (Day 7)
        requests: { cpu: 50m, memory: 128Mi, ephemeral-storage: 256Mi }
        limits:   { memory: 512Mi, ephemeral-storage: 1Gi }
      volumeMounts:
        - { name: tmp, mountPath: /tmp }
  volumes:
    - name: tmp
      emptyDir: { sizeLimit: 256Mi }
```

> 💬 Dify `sandbox`는 반대로 **특수한 경우**: 내부에서 seccomp로 사용자 코드를 다시 격리하기 때문에 이미지가 요구하는 설정이 있을 수 있습니다. "보안 설정을 무작정 다 켜면 동작하지 않는 앱도 있다 → 공식 차트의 securityContext를 기준으로 조정"하는 것이 현실적인 접근입니다.

### 4.3 PodSecurityPolicy → Pod Security Admission (p.145–148)
- 교재의 **PodSecurityPolicy(PSP)는 1.25에서 제거됨.**
- 대체: **Pod Security Admission** — 네임스페이스 라벨 하나로 3단계 표준 적용.

| 레벨 | 내용 |
|---|---|
| `privileged` | 제한 없음 (kube-system, CNI 등) |
| `baseline` | hostNetwork/hostPID/privileged/hostPath 등 **명백히 위험한 것** 금지 |
| `restricted` | baseline + runAsNonRoot, drop ALL, seccomp 필수 등 **강화 기준** |

| 모드 | 동작 |
|---|---|
| `enforce` | 위반 Pod **생성 거부** |
| `warn` | 생성은 하되 kubectl에 경고 |
| `audit` | 감사 로그에 기록 |

```bash
# archestra ns는 restricted 강제, dify ns는 baseline 강제 + restricted 경고
kubectl label ns archestra pod-security.kubernetes.io/enforce=restricted
kubectl label ns dify pod-security.kubernetes.io/enforce=baseline \
                      pod-security.kubernetes.io/warn=restricted
```
> 교재의 "사용자/그룹별로 다른 PSP 적용(RBAC 연동)" 같은 세밀한 정책은 이제 **Kyverno / OPA Gatekeeper** 같은 정책 엔진으로 구현합니다.

---

## 5. NetworkPolicy – Pod 네트워크 분리 (교재 p.149–152)

- 기본: **모든 Pod는 모든 Pod와 통신 가능** (Day 1 플랫 네트워크).
- NetworkPolicy는 **라벨 셀렉터로 대상 Pod를 고르고**, `ingress`(들어오는) / `egress`(나가는) 허용 규칙을 정의.
- 어떤 Pod에 하나라도 정책이 걸리면, 그 방향은 **명시적으로 허용한 것만 통과** (화이트리스트).
- `podSelector`, `namespaceSelector`, `ipBlock`(CIDR) 조합 가능. **CNI가 지원해야** 동작.

![NetworkPolicy: 특정 라벨 Pod만 DB 접근 허용](./images/p150.png)
*📖 교재 p.150 — NetworkPolicy: 특정 라벨 Pod만 DB 접근 허용*

![namespaceSelector로 네임스페이스 단위 허용](./images/p151.png)
*📖 교재 p.151 — namespaceSelector로 네임스페이스 단위 허용*

### 예제 6-2. Dify sandbox 격리
Dify의 `sandbox`는 사용자 코드를 실행합니다. 공식 구성에서 sandbox의 외부 접속은 **`ssrf_proxy`(Squid)를 통해서만** 나가도록 설계되어 있습니다 — 내부망(메타데이터 서버, DB 등)을 공격하는 SSRF를 막기 위해서입니다.

```yaml
# 1) sandbox로 들어오는 트래픽: api Pod만 허용
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: sandbox-ingress
  namespace: dify
spec:
  podSelector:
    matchLabels: { component: sandbox }
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - podSelector: { matchLabels: { component: api } }
        - podSelector: { matchLabels: { component: worker } }
      ports:
        - { port: 8194, protocol: TCP }
  egress:
    # 2) sandbox에서 나가는 트래픽: ssrf-proxy와 DNS만 허용
    - to:
        - podSelector: { matchLabels: { component: ssrf-proxy } }
      ports:
        - { port: 3128, protocol: TCP }
    - to:
        - namespaceSelector: {}
          podSelector: { matchLabels: { k8s-app: kube-dns } }
      ports:
        - { port: 53, protocol: UDP }
        - { port: 53, protocol: TCP }
```
> ⚠️ Egress를 막을 때 **DNS(53)를 빼먹는 실수**가 가장 흔합니다. 서비스 이름 해석이 안 돼 모든 호출이 실패합니다.

### 예제 6-3. 네임스페이스 간 허용 – Dify가 Archestra MCP Gateway 사용
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-dify
  namespace: archestra
spec:
  podSelector:
    matchLabels: { app.kubernetes.io/name: archestra-platform }
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: dify }
          podSelector:
            matchLabels: { component: api }      # 같은 항목 안 = AND 조건
        - namespaceSelector:
            matchLabels: { kubernetes.io/metadata.name: ingress-nginx }
      ports: [ { port: 3000 } ]
```
> `from` 목록에서 **같은 항목(`-`) 안**의 namespaceSelector+podSelector는 **AND**, **별개 항목**은 **OR**. 들여쓰기 한 칸 차이로 의미가 완전히 바뀝니다.

### 참고: 도메인 기반 제어의 한계
- 표준 NetworkPolicy는 **IP/CIDR만** 다룸. "MCP 서버는 `api.github.com`만 접속 허용" 같은 **도메인 규칙은 불가.**
- Archestra 문서도 이를 위해 FQDN 정책을 지원하는 구현(Cilium, GKE FQDNNetworkPolicy, EKS 등)이 필요하다고 안내합니다. Dify가 Squid 프록시(ssrf_proxy)를 두는 것도 같은 문제의 애플리케이션 레벨 해법입니다.

---

## 6. 실습 (15분)

> kind 기본 CNI(kindnet)는 NetworkPolicy를 지원하지 않을 수 있습니다. 실습 클러스터는 Calico 또는 Cilium 설치를 권장합니다.

```bash
# 1) Pod 생성 흐름 관찰
kubectl -n dify get events -w &
kubectl -n dify create deployment flow-demo --image=nginx:alpine
# Scheduled → Pulling → Created → Started 확인

# 2) 리더 확인
kubectl -n kube-system get lease

# 3) Pod Security Admission
kubectl label ns archestra pod-security.kubernetes.io/enforce=restricted --overwrite
kubectl -n archestra run bad --image=nginx            # 거부됨 (runAsNonRoot 등 미설정) → 메시지 읽기
kubectl -n archestra run good --image=nginxinc/nginx-unprivileged \
  --overrides='{"spec":{"securityContext":{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}},
  "containers":[{"name":"good","image":"nginxinc/nginx-unprivileged",
  "securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]}}}]}}'

# 4) NetworkPolicy
kubectl -n dify run sandbox --image=nginx:alpine -l component=sandbox --port=80
kubectl -n dify expose po sandbox --port=8194 --target-port=80
kubectl -n dify run api    --image=curlimages/curl -l component=api    -- sleep 3600
kubectl -n dify run hacker --image=curlimages/curl -l component=hacker -- sleep 3600
kubectl -n dify exec hacker -- curl -s -m 3 sandbox:8194 | head -3      # 성공 (정책 없음)
kubectl apply -f sandbox-ingress.yaml                                   # 예제 6-2 (ingress 부분)
kubectl -n dify exec api    -- curl -s -m 3 sandbox:8194 | head -3      # 성공
kubectl -n dify exec hacker -- curl -s -m 3 sandbox:8194 || echo BLOCKED
```

---

## 정리
- 모든 구성요소는 API 서버를 watch하며 자기 일을 한다 (선언형 + 컨트롤 루프).
- API 서버 파이프라인: 인증 → 인가 → Admission → etcd.
- 스케줄러: 필터링 → 점수. Pending이면 `describe`의 Events부터.
- Service는 kube-proxy가 만든 노드 커널 규칙(가상 IP → Pod IP)으로 구현된다.
- 신뢰할 수 없는 코드를 실행하는 Pod(MCP 서버, sandbox)는 non-root, drop ALL, 읽기 전용 FS, 토큰 미마운트, NetworkPolicy.
- PSP는 제거됨 → Pod Security Admission (ns 라벨).

## 퀴즈
1. 스케줄러가 죽으면 이미 실행 중인 Dify Pod는 어떻게 될까? 새 Pod는?
2. etcd를 4대로 구성하는 것이 3대보다 나쁜 이유는?
3. sandbox에 egress NetworkPolicy를 걸었더니 `ssrf-proxy` 호출이 `Could not resolve host`로 실패한다. 원인은?
4. NetworkPolicy `from`에서 namespaceSelector와 podSelector를 한 항목에 쓸 때와 두 항목으로 나눌 때의 차이는?

<details><summary>정답</summary>

1. 실행 중인 Pod는 영향 없음 (kubelet이 관리). 새 Pod는 Pending 상태로 대기.
2. 장애 허용 수는 1대로 같은데, 과반 필요 수(3)가 늘고 장애 확률만 증가.
3. DNS(53번 포트, kube-dns) egress를 허용하지 않았기 때문.
4. 한 항목 = AND(그 ns의 그 Pod만), 두 항목 = OR(그 ns 전체 또는 같은 ns의 그 Pod).
</details>

## 다음 시간 예고
Dify worker에 문서 업로드가 몰리면 어떻게 자동으로 늘릴까? GPU 노드에는 LLM 관련 Pod만 올리려면? → **리소스 관리, HPA, Taint/Affinity**
