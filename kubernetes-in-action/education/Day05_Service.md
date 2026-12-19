# Day 5. Service: 클라이언트가 Pod를 찾고 접속하게 하기

## 학습 목표
1. Service가 왜 필요한지, 어떻게 Pod를 찾는지(셀렉터, Endpoints) 설명할 수 있다.
2. 클러스터 내부에서 DNS 이름으로 Service에 접속할 수 있다.
3. NodePort, LoadBalancer, Ingress의 차이를 구분할 수 있다.
4. Readiness Probe와 Liveness Probe의 차이를 설명할 수 있다.

---

## 1. Service 소개 (5.1절)

### 1.1 왜 필요한가
- Pod는 **수시로 생기고 사라지며** (스케일, 장애, 노드 이동) **IP도 바뀝니다.**
- Pod IP는 스케줄된 뒤에야 정해지므로 클라이언트가 미리 알 수 없습니다.
- 같은 일을 하는 Pod가 여러 개라면, 클라이언트는 **어느 하나**에만 접속하면 됩니다.

→ **Service = 같은 기능을 하는 Pod 그룹 앞에 놓인 고정된 진입점 (IP + 포트)**. Service가 살아 있는 동안 IP는 바뀌지 않습니다.

![그림 5.1](./images/fig05_01.png)
*📖 Kubernetes in Action 그림 5.1 (p.122) — 내부 클라이언트(프론트엔드 Pod)와 외부 클라이언트 모두 Service를 통해 Pod에 접속한다*

### 1.2 Service 만들기
Service도 **라벨 셀렉터**로 대상 Pod를 고릅니다.

![그림 5.2](./images/fig05_02.png)
*📖 Kubernetes in Action 그림 5.2 (p.123) — 라벨 셀렉터(app=kubia)가 어떤 Pod가 Service에 속하는지 결정한다*

```yaml
# Chapter05/kubia-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: kubia
spec:
  ports:
  - port: 80           # Service가 받는 포트
    targetPort: 8080   # Pod(컨테이너)의 포트
  selector:
    app: kubia
```

```bash
kubectl get svc kubia      # CLUSTER-IP: 10.111.249.153 같은 가상 IP (클러스터 내부에서만 접근)
kubectl exec <아무 pod> -- curl -s http://10.111.249.153
```

![그림 5.3](./images/fig05_03.png)
*📖 Kubernetes in Action 그림 5.3 (p.125) — kubectl exec로 Pod 안에서 curl을 실행해 Service 접속을 테스트: 요청이 무작위 Pod로 전달됨*

> 💡 `kubectl exec <pod> -- <명령>`의 `--` 는 "여기부터는 kubectl 옵션이 아니라 컨테이너에서 실행할 명령"이라는 뜻.

**옵션**
- `sessionAffinity: ClientIP` → 같은 클라이언트 IP는 같은 Pod로 (쿠키 기반은 없음: Service는 L4(TCP/UDP)에서 동작)
- 포트 여러 개, **이름 붙인 포트** (`targetPort: http`) → Pod의 포트 번호가 바뀌어도 Service 수정 불필요

### 1.3 Service 찾기 (Service Discovery)
클라이언트 Pod는 Service IP를 어떻게 알까요?

**① 환경변수** — Pod가 시작될 때 **이미 존재하던** Service 정보가 들어감
```bash
kubectl exec <pod> -- env | grep KUBIA
# KUBIA_SERVICE_HOST=10.111.249.153
# KUBIA_SERVICE_PORT=80
```

**② DNS (권장)** — 클러스터의 DNS 서버(CoreDNS, kube-system 네임스페이스)가 Service 이름을 IP로 변환
```
kubia.default.svc.cluster.local      # <서비스>.<네임스페이스>.svc.cluster.local
kubia.default                        # 짧게
kubia                                # 같은 네임스페이스면 이름만
```
```bash
kubectl exec -it <pod> -- bash
curl http://kubia        # 됨
ping kubia               # 안 됨! Service IP는 가상 IP라 ICMP에 응답하지 않음
```

---

## 2. 클러스터 밖의 서비스에 연결하기 (5.2절)
Service와 Pod 사이에는 사실 **Endpoints** 라는 리소스가 있습니다 — Service가 트래픽을 보낼 IP:포트 목록.

```bash
kubectl get endpoints kubia
# NAME    ENDPOINTS
# kubia   10.108.1.4:8080,10.108.2.5:8080,10.108.2.6:8080
```
> ⚠️ 최신 버전: 대규모 클러스터를 위해 **EndpointSlice**로 바뀌었습니다 (`kubectl get endpointslices`). 개념은 같습니다.

- **셀렉터 없는 Service + 직접 만든 Endpoints** → 외부 서버 IP로 트래픽 전달
- **ExternalName** Service → DNS CNAME. `externalName: api.somecompany.com`

![그림 5.4](./images/fig05_04.png)
*📖 Kubernetes in Action 그림 5.4 (p.133) — 셀렉터 없는 Service와 수동 Endpoints로 외부 서버 2대에 연결*

> 장점: 나중에 외부 서비스를 클러스터 안으로 옮겨도 **클라이언트 설정은 그대로**.

---

## 3. 외부 클라이언트에 Service 노출하기 (5.3절)

![그림 5.5](./images/fig05_05.png)
*📖 Kubernetes in Action 그림 5.5 (p.135) — 외부 클라이언트에 Service를 노출하는 방법*

| 타입 | 접속 방법 | 특징 |
|---|---|---|
| **ClusterIP** (기본) | 클러스터 내부에서만 | |
| **NodePort** | `<아무 노드 IP>:<노드포트(30000–32767)>` | 모든 노드에 같은 포트가 열림 |
| **LoadBalancer** | 클라우드 로드밸런서의 공인 IP | NodePort + 외부 LB 자동 생성 |
| **Ingress** | 도메인/경로별 HTTP 라우팅 | IP 하나로 여러 Service |

### 3.1 NodePort
```yaml
# Chapter05/kubia-svc-nodeport.yaml
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30123
  selector:
    app: kubia
```

![그림 5.6](./images/fig05_06.png)
*📖 Kubernetes in Action 그림 5.6 (p.137) — 외부 클라이언트가 노드 1 또는 노드 2의 30123 포트로 접속 → 아무 Pod로 전달*

### 3.2 LoadBalancer
```yaml
spec:
  type: LoadBalancer
```

![그림 5.7](./images/fig05_07.png)
*📖 Kubernetes in Action 그림 5.7 (p.140) — 외부 클라이언트 → 로드밸런서(공인 IP) → 노드의 NodePort → Pod*

### 3.3 externalTrafficPolicy: Local
기본적으로 노드에 들어온 요청이 **다른 노드의 Pod로 다시 전달**될 수 있습니다 (네트워크 홉 추가, 클라이언트 IP 손실).
`externalTrafficPolicy: Local` → 요청을 받은 노드의 Pod로만 보냄. 단, 부하가 고르지 않을 수 있음.

![그림 5.8](./images/fig05_08.png)
*📖 Kubernetes in Action 그림 5.8 (p.142) — Local 정책을 쓰면 노드 단위로 나눠서, Pod가 하나인 노드의 Pod에 50%가 몰릴 수 있다*

> 자세한 동작(SNAT, healthCheckNodePort, internalTrafficPolicy)은 문서 끝 **부록**을 참고하세요.

---

## 4. Ingress (5.4절)

### 4.1 왜 Ingress인가
- LoadBalancer는 **Service마다 공인 IP와 LB가 하나씩** 필요 → 비쌈.
- Ingress는 **하나의 IP**로 여러 Service에 **호스트 이름·URL 경로별로** 라우팅 (L7, HTTP).
- 쿠키 기반 세션 고정, TLS 종료 같은 HTTP 기능 제공.

![그림 5.9](./images/fig05_09.png)
*📖 Kubernetes in Action 그림 5.9 (p.143) — Ingress 하나로 foo.example.com → Service A, bar.example.com → Service B 등 여러 Service를 노출*

> Ingress 리소스만으로는 동작하지 않습니다. **Ingress 컨트롤러**(nginx-ingress 등)가 클러스터에 설치되어 있어야 합니다.

### 4.2 Ingress 만들기
```yaml
# 책: extensions/v1beta1 → ⚠️ 최신: networking.k8s.io/v1
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kubia
spec:
  ingressClassName: nginx
  rules:
  - host: kubia.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: kubia-nodeport
            port:
              number: 80
```

![그림 5.10](./images/fig05_10.png)
*📖 Kubernetes in Action 그림 5.10 (p.146) — 클라이언트 → DNS 조회 → Ingress 컨트롤러에 Host 헤더와 함께 요청 → Endpoints에서 Pod 선택 → Pod로 직접 전달*

> Ingress 컨트롤러는 Service IP를 거치지 않고 **Endpoints의 Pod로 직접** 보냅니다.

- 경로별: `/kubia` → kubia, `/bar` → bar 서비스
- 호스트별: `foo.example.com`, `bar.example.com`
- TLS: 인증서를 Secret으로 만들고 `spec.tls`에 지정 (Chapter05/kubia-ingress-tls.yaml)

---

## 5. Readiness Probe: 준비된 Pod만 트래픽 받기 (5.5절)
Pod가 막 시작되어 **아직 요청을 처리할 준비가 안 된 상태**(설정 로딩, 캐시 워밍업)라면?

- Readiness Probe가 실패하면 → Pod를 **Service의 Endpoints에서 제외** (재시작하지 않음!)
- 다시 성공하면 → Endpoints에 다시 추가

![그림 5.11](./images/fig05_11.png)
*📖 Kubernetes in Action 그림 5.11 (p.150) — Readiness Probe가 실패한 Pod는 Service의 Endpoints에서 빠지고, 클라이언트 요청을 받지 않는다*

```yaml
# Chapter05/kubia-rc-readinessprobe.yaml (일부)
readinessProbe:
  exec:
    command: [ls, /var/ready]   # 파일이 있으면 준비 완료
```

| | Liveness Probe | Readiness Probe |
|---|---|---|
| 질문 | 살아 있나? | 요청 받을 준비 됐나? |
| 실패 시 | 컨테이너 **재시작** | Service에서 **제외** |
| 기본값 | 없으면 항상 살아 있다고 간주 | 없으면 시작 즉시 준비됐다고 간주 |

> 실무 원칙: **Readiness Probe는 항상 정의하세요.** 없으면 앱이 준비되기 전에 요청이 들어가 에러가 납니다. 그리고 앱 종료 시 직접 Readiness를 끌 필요는 없습니다 (Pod 삭제 시 쿠버네티스가 Endpoints에서 자동 제거).

---

## 6. Headless Service (5.6절)
`clusterIP: None` 으로 만들면 Service IP가 없고, **DNS 조회 시 모든 Pod의 IP 목록**을 돌려줍니다.
- 클라이언트가 Pod 각각에 직접 연결해야 할 때 (예: 데이터베이스 클러스터, Day 9 StatefulSet)
```bash
kubectl run dnsutils --rm -it --image=tutum/dnsutils --restart=Never -- nslookup kubia-headless
```

## 7. 문제 해결 체크리스트 (5.7절)
1. Service IP는 **클러스터 안에서만** 접속 가능.
2. Service IP에 `ping` 하지 말 것 (응답 안 함).
3. Readiness Probe가 성공하고 있나?
4. `kubectl get endpoints <svc>` 로 Pod가 등록됐는지.
5. FQDN으로 안 되면 Service IP로 시도.
6. **Service 포트(port)** 로 접속했나? targetPort가 아님.
7. Pod IP로 직접 접속해서 앱 자체가 응답하는지.
8. 앱이 `localhost`가 아니라 `0.0.0.0` 에 바인딩되어 있나?

---

## 8. 실습 (30분)

```bash
cd ../Chapter05          # education 폴더에서 시작

# 0) 대상 Pod 준비
kubectl create deployment kubia --image=luksa/kubia --replicas=3
# (create deployment는 app=kubia 라벨을 자동으로 붙임)

# 1) ClusterIP Service
kubectl create -f kubia-svc.yaml
kubectl get svc,endpoints kubia
POD=$(kubectl get po -l app=kubia -o name | head -1)
kubectl exec $POD -- curl -s http://kubia                # DNS 이름
for i in 1 2 3 4; do kubectl exec $POD -- curl -s http://kubia; done   # 여러 Pod가 응답
kubectl exec $POD -- env | grep KUBIA_SERVICE
kubectl exec $POD -- cat /etc/resolv.conf               # search 도메인 확인

# 2) Pod 개수를 바꾸며 Endpoints 관찰
kubectl scale deployment kubia --replicas=1
kubectl get endpoints kubia
kubectl scale deployment kubia --replicas=3

# 3) NodePort
kubectl create -f kubia-svc-nodeport.yaml
kubectl get svc kubia-nodeport
# kind: docker exec로 노드 안에서 접속
docker exec kia-worker curl -s localhost:30123
# minikube: curl $(minikube ip):30123

# 4) Ingress (minikube: minikube addons enable ingress)
#    kind는 ingress-nginx 설치: https://kind.sigs.k8s.io/docs/user/ingress/
#    위 4.2절의 YAML로 Ingress 생성 후
kubectl get ingress
curl -H "Host: kubia.example.com" http://<ingress 주소>

# 5) Headless Service
kubectl create -f kubia-svc-headless.yaml
kubectl run dns --rm -it --image=busybox:1.28 --restart=Never -- nslookup kubia-headless

# 정리
kubectl delete svc kubia kubia-nodeport kubia-headless; kubectl delete ingress --all
```

**Readiness Probe 실습 (선택)**
```bash
kubectl delete deployment kubia
kubectl create -f kubia-rc-readinessprobe.yaml          # /var/ready 파일이 없어 READY 0/1
kubectl get po
kubectl get endpoints kubia                             # 비어 있음
kubectl exec <pod> -- touch /var/ready                  # 하나만 준비 완료
kubectl get po,endpoints kubia                          # 그 Pod만 등록
```

---

## 정리
- Service = Pod 그룹의 **고정 IP·포트·DNS 이름**. 라벨 셀렉터로 대상 결정, Endpoints(Slice)에 실제 Pod IP.
- 내부: ClusterIP + DNS (`<svc>.<ns>.svc.cluster.local`).
- 외부: NodePort → LoadBalancer → **Ingress**(HTTP, 하나의 IP로 여러 서비스).
- **Readiness**는 트래픽 제외, **Liveness**는 재시작.
- Headless Service는 Pod IP 목록을 DNS로 돌려준다.

## 퀴즈
1. Service의 port와 targetPort의 차이는?
2. 다른 네임스페이스 `shop`의 Service `cart`에 접속할 DNS 이름은?
3. Service IP에 ping이 안 되는 이유는?
4. Service가 10개라면 LoadBalancer보다 Ingress가 유리한 이유는?
5. Readiness Probe가 실패하면 컨테이너는 재시작되나?

<details><summary>정답</summary>

1. port는 Service가 받는 포트, targetPort는 트래픽을 전달할 Pod(컨테이너)의 포트.
2. `cart.shop` (또는 `cart.shop.svc.cluster.local`).
3. Service IP는 실제 네트워크 인터페이스가 없는 가상 IP이고, iptables/IPVS 규칙으로 특정 포트만 전달되기 때문.
4. 공인 IP·로드밸런서 하나로 호스트/경로별로 여러 Service에 라우팅할 수 있어 비용이 적다.
5. 아니다. Service Endpoints에서 빠질 뿐이다.
</details>

## 다음 시간 예고
컨테이너가 재시작되면 그 안의 파일은 모두 사라집니다. 데이터를 지키는 **Volume**을 배웁니다.

---

## 부록. externalTrafficPolicy 자세히 보기

> 책 범위 밖의 보충 자료입니다. 3.3절을 더 깊이 다룹니다. 책이 쓰인 시점에는 annotation(`service.beta.kubernetes.io/external-traffic: OnlyLocal`)으로 설정했지만, 지금은 `spec.externalTrafficPolicy` 필드를 씁니다.

### C.1 한 줄 요약
외부에서 노드로 들어온 트래픽을 **다른 노드의 Pod로도 넘길지(`Cluster`)**, **그 노드에 있는 Pod에만 보낼지(`Local`)**를 정하는 설정입니다.
- 적용 대상: 외부 트래픽을 받는 **NodePort, LoadBalancer** 타입 (ClusterIP에는 의미 없음)
- 값: `Cluster`(기본값), `Local`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: kubia-nodeport
spec:
  type: NodePort
  externalTrafficPolicy: Local   # 기본값은 Cluster
  selector:
    app: kubia
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30123
```

### C.2 `Cluster` (기본값)
```
Client ──▶ Node A:30123 ──(kube-proxy)──▶ Pod (Node B)
             │  SNAT: 출발지 IP를 Node A의 IP로 바꿈
             └─ 추가 홉 발생
```
- 어느 노드로 들어오든 kube-proxy가 클러스터 **전체 Pod 중 하나**로 보낸다.
- 선택된 Pod가 다른 노드에 있으면 **네트워크 홉이 하나 더** 생긴다.
- 응답이 같은 노드를 거쳐 돌아오도록 **SNAT**을 한다 → Pod는 **클라이언트의 실제 IP를 모르고** 노드 IP만 본다.
- 장점: Pod 수 기준으로 **고르게 분산**되고, Pod가 없는 노드로 들어와도 요청이 성공한다.

### C.3 `Local`
```
Client ──▶ Node A:30123 ──▶ Pod (Node A)     ✅ 출발지 IP 보존, 추가 홉 없음
Client ──▶ Node C:30123 ──▶ (로컬 Pod 없음)   ❌ 패킷 드롭
```
- 트래픽을 받은 **노드의 Pod로만** 보낸다.
- SNAT이 없어 **클라이언트의 실제 IP가 보존**된다 (접근 로그, IP 기반 접근 제어, 지역 판별 등).
- 추가 홉이 없어 지연이 줄어든다.

**주의할 점**
1. **Pod가 없는 노드로 들어온 요청은 버려진다.** NodePort로 직접 접속할 때는 Pod가 있는 노드 IP를 써야 한다.
2. **부하가 고르지 않을 수 있다.** 로드밸런서는 노드 단위로 분산하기 때문이다 (그림 5.8).
   ```
   LB ─ 50% ─▶ Node A (Pod 1개)  → Pod 하나가 50%를 처리
      └ 50% ─▶ Node B (Pod 3개)  → Pod 하나당 약 16.7%
   ```
   Pod Anti-Affinity나 Topology Spread Constraints로 Pod를 노드마다 고르게 배치하면 줄일 수 있다.

### C.4 LoadBalancer + Local: `healthCheckNodePort`
`type: LoadBalancer`에 `Local`을 쓰면 Kubernetes가 **`healthCheckNodePort`를 자동 할당**합니다. 각 노드의 kube-proxy가 이 포트에서 응답합니다.
- 로컬에 Ready 상태인 Pod가 있으면 **200**
- 없으면 **503**

클라우드 로드밸런서는 이 헬스체크를 보고 **Pod가 있는 노드에만** 트래픽을 보냅니다. 그래서 C.3의 "패킷 드롭" 문제는 LoadBalancer 타입에서는 사실상 해결되고, NodePort로 직접 접속할 때만 신경 쓰면 됩니다.

```bash
kubectl get svc kubia-lb -o jsonpath='{.spec.healthCheckNodePort}'
```

### C.5 비교

| 항목 | `Cluster` (기본) | `Local` |
|---|---|---|
| 트래픽 전달 대상 | 클러스터 전체 Pod | 받은 노드의 Pod만 |
| 클라이언트 IP | ❌ 노드 IP로 바뀜 (SNAT) | ✅ 보존 |
| 네트워크 홉 | 추가 홉 가능 | 없음 |
| 부하 분산 | Pod 수 기준으로 고르게 | 노드 기준이라 불균형 가능 |
| Pod 없는 노드로 접속 | 성공 | **실패 (드롭)** |
| 주 사용처 | 일반 서비스 | 클라이언트 IP가 필요할 때, Ingress Controller 앞단 |

실무에서 가장 흔한 사례는 **Ingress Controller(nginx 등)의 LoadBalancer Service를 `Local`로 두는 것**입니다. 그래야 애플리케이션까지 실제 클라이언트 IP가 전달됩니다. 다른 방법으로는 L7 로드밸런서의 `X-Forwarded-For` 헤더나 PROXY protocol이 있습니다.

### C.6 참고: `internalTrafficPolicy`
이름이 비슷한 `internalTrafficPolicy`는 **클러스터 내부에서 ClusterIP로 들어오는 트래픽**에 적용됩니다.
- `Local`이면 요청을 보낸 Pod와 같은 노드의 Pod로만 보낸다.
- DaemonSet으로 띄운 노드 로컬 에이전트(로그 수집기, DNS 캐시 등)에 접속할 때 유용하다. (Day04 DaemonSet 참고)

| 설정 | 적용 대상 트래픽 |
|---|---|
| `externalTrafficPolicy` | 외부 → NodePort / LoadBalancer |
| `internalTrafficPolicy` | 클러스터 내부 → ClusterIP |
