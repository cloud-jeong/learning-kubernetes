# Day 1. 쿠버네티스 첫걸음 & Pod

> 교재 범위: 1장 Docker/Container, 2장 Pod (PDF p.2–16)
> 예제: Dify `sandbox` · `api`, Archestra `archestra-platform`

## 학습 목표
1. 쿠버네티스가 **왜** 필요한지, 클러스터가 어떤 구성요소로 이뤄지는지 큰 그림을 설명할 수 있다.
2. Pod가 무엇이고, 왜 컨테이너가 아니라 Pod 단위로 배포하는지 설명할 수 있다.
3. YAML로 Pod를 만들고, 라벨·어노테이션·네임스페이스로 관리할 수 있다.
4. Liveness Probe로 컨테이너 자가 치유(self-healing)를 설정할 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:10 | 오리엔테이션: 오늘 다룰 예제 서비스(Dify, Archestra) 소개 |
| 0:10–0:20 | 쿠버네티스 큰 그림 (Control Plane / Worker Node) |
| 0:20–0:40 | Pod 개념, 컨테이너 격리, 멀티 컨테이너 Pod |
| 0:40–0:50 | YAML 구조, 라벨·어노테이션·네임스페이스 |
| 0:50–0:55 | 휴식 |
| 0:55–1:05 | Pod 삭제 흐름, Liveness Probe |
| 1:05–1:25 | 실습 |
| 1:25–1:30 | 정리 & 퀴즈 |

---

## 0. 오늘의 예제 서비스 소개 (10분)

### Dify – LLM 애플리케이션 개발 플랫폼
사용자가 웹 UI에서 챗봇/워크플로를 만들면, 뒤에서 여러 컴포넌트가 협력합니다.

```
                 ┌──────────┐
 브라우저 ─────▶ │  nginx   │──── /           ──▶ web (Next.js, :3000)
                 │ (Ingress)│──── /api, /v1   ──▶ api (Flask, :5001)
                 └──────────┘                         │
                                                       ├─▶ worker (Celery, 비동기 작업)
                                                       ├─▶ sandbox (:8194, 사용자 코드 실행)
                                                       ├─▶ plugin-daemon (:5002)
                                                       ├─▶ PostgreSQL / Redis
                                                       └─▶ Weaviate (벡터 DB)
```

### Archestra – MCP(Model Context Protocol) 플랫폼
AI 에이전트가 쓸 MCP 서버를 사내에서 안전하게 운영·통제하는 플랫폼입니다.

```
 사용자/에이전트 ──▶ archestra-platform (:3000, UI + API + LLM Proxy + MCP Gateway)
                          │
                          ├─▶ PostgreSQL (pgvector)
                          └─▶ (쿠버네티스 API 호출) ──▶ MCP 서버 Pod들을 직접 생성/삭제
```

> 포인트: Archestra는 "쿠버네티스 위에서 도는 앱"이면서 동시에 "쿠버네티스를 조작하는 앱"입니다. Day 5(RBAC)에서 다시 만납니다.

---

## 1. 쿠버네티스 큰 그림 (교재 p.119–120 선행 소개)

| 구성요소 | 위치 | 하는 일 (한 줄) |
|---|---|---|
| API Server | Control Plane | 모든 요청의 관문. `kubectl`도 결국 여기에 REST 호출 |
| etcd | Control Plane | 클러스터의 모든 상태를 저장하는 key-value DB |
| Scheduler | Control Plane | 새 Pod를 **어느 노드에** 놓을지 결정 |
| Controller Manager | Control Plane | "원하는 상태 = 현재 상태"가 되도록 계속 맞춤 |
| kubelet | 각 Worker Node | 자기 노드에 배정된 Pod의 컨테이너를 실제로 실행 |
| kube-proxy | 각 Worker Node | Service IP → Pod IP 트래픽 전달 규칙 관리 |
| 컨테이너 런타임 | 각 Worker Node | containerd 등 (교재의 Docker 자리) |

> 핵심 철학: **선언형(Declarative)**. "Dify api를 3개 띄워줘"라고 원하는 상태를 선언하면, 쿠버네티스가 알아서 맞춰 줍니다. 상세 내부 구조는 Day 6.

![쿠버네티스 아키텍처: Control Plane + Worker Node](./images/p120.png)
*📖 교재 p.120 — 쿠버네티스 아키텍처: Control Plane + Worker Node*

---

## 2. Pod 소개 (교재 p.4–8)

### 2.1 Pod란?
- 쿠버네티스의 **기본 빌딩 블록**. 쿠버네티스는 컨테이너가 아니라 **Pod를 배포**한다.
- Pod 안에 컨테이너가 여러 개 있을 수 있지만, **하나의 Pod는 여러 노드에 걸칠 수 없다.**
- **스케일링의 기본 단위**: Dify api를 3배로 늘린다 = api Pod를 3개로 늘린다.

### 2.2 왜 Pod가 필요한가?
- 컨테이너는 "1 컨테이너 = 1 프로세스"로 설계됨 (상태 유지, 로그 관리가 쉬움).
- 여러 프로세스를 함께 돌려야 한다면? → 여러 컨테이너를 **하나의 Pod로 묶는다.**

### 2.3 Pod 안의 컨테이너는 무엇을 공유하나?

| 공유함 | 공유하지 않음 |
|---|---|
| Network 네임스페이스 (같은 IP, 같은 포트 공간 → `localhost`로 통신) | 파일시스템 (공유하려면 **볼륨** 사용, Day 4) |
| UTS 네임스페이스 (호스트명) | |
| IPC 네임스페이스 | |

> 같은 Pod의 컨테이너끼리 **포트가 겹치면 안 됩니다.** (둘 다 80번 X)

### 2.4 플랫 네트워크 (p.6)
- 클러스터의 모든 Pod는 **하나의 평평한 네트워크**에 있다. NAT 없이 Pod IP로 서로 직접 통신.
- 예: Dify `api` Pod(10.244.1.5)가 `sandbox` Pod(10.244.2.7)를 노드가 달라도 IP로 바로 호출 가능.

![플랫 네트워크 – 노드가 달라도 Pod IP로 직접 통신](./images/p006.png)
*📖 교재 p.6 — 플랫 네트워크 – 노드가 달라도 Pod IP로 직접 통신*

### 2.5 하나의 Pod에 넣을까, 나눌까? (p.8)

교재의 판단 기준을 Dify에 적용해 봅시다.

| 질문 | api + worker 를 한 Pod에? |
|---|---|
| 반드시 같은 호스트에서 실행돼야 하나? | 아니오 (Redis 큐로만 통신) |
| 하나의 단위로 함께 스케일돼야 하나? | 아니오 (작업량이 많으면 worker만 늘리고 싶다) |
| 독립적인 컴포넌트인가? | 예 |
| **결론** | **별도 Pod로 분리** |

반대로 **같은 Pod에 넣는 경우** = 주 컨테이너 + 보조(사이드카) 컨테이너
- 예: Dify `api` + 로그 수집 사이드카(fluent-bit)
- 예: Archestra on GKE + Cloud SQL Auth Proxy 사이드카 (DB 접속을 localhost로 중계)

---

## 3. YAML로 Pod 정의하기 (교재 p.9)

Pod YAML의 4대 구성: **apiVersion/kind**(타입) · **metadata**(이름, 네임스페이스, 라벨) · **spec**(컨테이너, 볼륨) · **status**(쿠버네티스가 채우는 현재 상태)

### 예제 1-1. Dify sandbox Pod

```yaml
# dify-sandbox-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: dify-sandbox
  namespace: dify
  labels:
    app: dify
    component: sandbox
    tier: backend
  annotations:
    description: "사용자 워크플로의 Python/Node.js 코드를 격리 실행"
spec:
  containers:
    - name: sandbox
      image: langgenius/dify-sandbox:0.2.12
      ports:
        - containerPort: 8194
      env:
        - name: API_KEY
          value: "dify-sandbox"        # 교육용. 실제로는 Secret (Day 5)
        - name: GIN_MODE
          value: "release"
        - name: WORKER_TIMEOUT
          value: "15"
        - name: ENABLE_NETWORK
          value: "true"
```

```bash
kubectl apply -f dify-sandbox-pod.yaml
kubectl -n dify get po -o wide
kubectl -n dify get po dify-sandbox -o yaml   # status 섹션까지 확인
kubectl explain pod.spec.containers            # 필드 설명서
```

---

## 4. 라벨 (교재 p.10)

- 모든 리소스에 붙일 수 있는 **임의의 key=value**. 리소스를 **선택(select)** 하는 기준이 된다.
- Service, Deployment가 "어떤 Pod를 관리할지" 찾는 방법이 바로 **라벨 셀렉터**. (Day 2, 3의 핵심)

### Dify에 권장 라벨 체계 적용

| 라벨 | 예 | 용도 |
|---|---|---|
| `app.kubernetes.io/name` | `dify` | 앱 이름 |
| `app.kubernetes.io/component` | `api`, `worker`, `web`, `sandbox` | 컴포넌트 구분 |
| `app.kubernetes.io/version` | `1.x.x` | 버전 |
| `env` | `dev`, `prod` | 환경 |

```bash
# 라벨 추가/수정/조회
kubectl -n dify label po dify-sandbox env=dev
kubectl -n dify label po dify-sandbox env=prod --overwrite
kubectl -n dify get po --show-labels
kubectl -n dify get po -L component,env

# 라벨 셀렉터
kubectl -n dify get po -l component=sandbox
kubectl -n dify get po -l 'component in (api, worker)'
kubectl -n dify get po -l 'component notin (web)'
kubectl -n dify get po -l '!env'               # env 라벨이 없는 Pod
```

## 5. 어노테이션 (교재 p.11)
- `metadata.annotations`. **선택 용도가 아닌 부가 정보** (최대 256KB).
- 실제 예: Archestra/Dify Helm 차트가 `checksum/config: <해시>` 어노테이션을 Pod 템플릿에 넣어, ConfigMap이 바뀌면 Pod가 재시작되게 함.

```bash
kubectl -n dify annotate po dify-sandbox owner="ai-platform-team"
```

## 6. 네임스페이스 (교재 p.12)
- 리소스를 **이름 범위로 그룹핑**. 이름은 네임스페이스 안에서만 유일하면 됨.
- 실무 예: `dify`, `archestra`, `monitoring` 네임스페이스로 팀/서비스 분리. Archestra는 MCP 서버 Pod를 띄울 네임스페이스를 `ARCHESTRA_ORCHESTRATOR_K8S_NAMESPACE`로 지정.
- ⚠️ 네임스페이스는 **네트워크 격리를 보장하지 않는다** → NetworkPolicy 필요 (Day 6).

```bash
kubectl get ns
kubectl create namespace dify
kubectl -n dify get po            # = --namespace dify
kubectl config set-context --current --namespace=dify   # 기본 ns 변경 (편의)
```

---

## 7. Pod 삭제 흐름 (교재 p.13)

```
kubectl delete po X
   └─▶ 각 컨테이너에 SIGTERM 전송 → 앱이 정리 작업(진행 중인 요청 마무리)
        └─▶ terminationGracePeriodSeconds(기본 30초) 대기
             └─▶ 그래도 살아 있으면 SIGKILL
```

- 실제 예: Archestra Helm 값 `archestra.terminationGracePeriodSeconds`, `archestra.shutdown.requestDrainSeconds` — 종료 시 `/ready`가 503을 반환해 새 요청을 끊고, 진행 중인 LLM 스트리밍 응답을 마무리할 시간을 줌.
- Dify `worker`(Celery)도 SIGTERM을 받으면 실행 중인 문서 인덱싱 작업을 마무리하려 하므로 grace period를 넉넉히(예: 60–120초).

```bash
kubectl -n dify delete po dify-sandbox
kubectl -n dify delete po -l component=sandbox
kubectl -n dify delete po --all
kubectl delete ns dify        # 네임스페이스와 그 안의 모든 리소스 삭제
```

## 8. 자주 쓰는 Pod 명령 (교재 p.14)

```bash
kubectl -n dify logs dify-sandbox
kubectl -n dify logs <pod> -c <container>      # 멀티 컨테이너 Pod
kubectl -n dify logs <pod> --previous          # 재시작 전 컨테이너 로그
kubectl -n dify describe po dify-sandbox        # Events 확인이 디버깅의 시작
kubectl -n dify exec -it dify-sandbox -- sh
kubectl -n dify port-forward dify-sandbox 8194:8194
```

---

## 9. Liveness Probe (교재 p.15–16)

kubelet이 주기적으로 컨테이너가 **살아 있는지** 확인하고, 실패하면 **컨테이너를 재시작**합니다.

| 유형 | 성공 조건 | Dify/Archestra 예 |
|---|---|---|
| `httpGet` | 2xx, 3xx 응답 | Dify api `GET /health`, sandbox `GET /health` |
| `tcpSocket` | TCP 연결 성공 | Redis `:6379`, PostgreSQL `:5432` |
| `exec` | 명령 종료코드 0 | PostgreSQL `pg_isready -U postgres` |

### 예제 1-2. Dify api Pod + Liveness Probe

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dify-api
  namespace: dify
  labels: { app: dify, component: api }
spec:
  containers:
    - name: api
      image: langgenius/dify-api:1.4.0
      env:
        - name: MODE
          value: api
      ports:
        - containerPort: 5001
      livenessProbe:
        httpGet:
          path: /health
          port: 5001
        initialDelaySeconds: 30   # 앱 기동 시간 고려 (교재: 항상 초기 지연 설정)
        periodSeconds: 10
        timeoutSeconds: 3
        failureThreshold: 3
```

### 교재의 Liveness 설정 원칙
1. **모든 컨테이너에** 설정한다.
2. kubelet이 계속 호출하므로 **가볍게** 구현한다. (DB 조회까지 하는 무거운 health 체크 X)
3. 앱 시작 시간을 고려해 **초기 지연**을 준다. (요즘은 `startupProbe`를 함께 사용)

> ⚠️ 함정: Liveness에서 DB 연결까지 확인하면, DB 장애 시 **모든 api Pod가 동시에 재시작 루프**에 빠집니다. 외부 의존성 확인은 Readiness(Day 3)에서!

### 종료 코드 읽기
- `137 = 128 + 9 (SIGKILL)` → 대개 **OOMKilled** 또는 Liveness 실패 후 강제 종료
- `143 = 128 + 15 (SIGTERM)` → 정상 종료 요청
- `kubectl get po`의 RESTARTS는 **Pod가 아니라 컨테이너의** 재시작 횟수

---

## 10. 실습 (20분)

### 실습 1-1. Dify sandbox Pod 실행 & 접속
```bash
kubectl apply -f dify-sandbox-pod.yaml
kubectl -n dify port-forward dify-sandbox 8194:8194 &
curl -s localhost:8194/health
```

### 실습 1-2. 멀티 컨테이너 Pod – localhost 공유 확인
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api-with-sidecar
  namespace: dify
spec:
  containers:
    - name: main
      image: nginx:alpine            # api 역할 대역
    - name: sidecar
      image: curlimages/curl
      command: ["sh", "-c", "while true; do curl -s -o /dev/null -w '%{http_code}\n' localhost:80; sleep 5; done"]
```
```bash
kubectl -n dify logs api-with-sidecar -c sidecar   # 200이 찍히면 localhost 공유 확인
```

### 실습 1-3. Liveness 실패 체험
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-fail
  namespace: dify
spec:
  containers:
    - name: app
      image: nginx:alpine
      livenessProbe:
        httpGet: { path: /not-exist, port: 80 }   # 일부러 404
        initialDelaySeconds: 5
        periodSeconds: 5
```
```bash
kubectl -n dify get po liveness-fail -w           # RESTARTS 증가 관찰
kubectl -n dify describe po liveness-fail | tail   # "Liveness probe failed" 이벤트
```

### 실습 1-4. 라벨 셀렉터 연습
위 Pod들에 `component` 라벨을 붙인 뒤 `-l`로 골라 조회·삭제해 보세요.

---

## 정리
- Pod = 쿠버네티스 배포·스케일의 최소 단위. 같은 Pod의 컨테이너는 IP/포트를 공유.
- 독립적으로 스케일할 컴포넌트(Dify api/worker)는 **별도 Pod**, 보조 역할은 **사이드카**.
- 라벨은 "선택"용, 어노테이션은 "설명"용, 네임스페이스는 "이름 범위" 분리용.
- Liveness Probe는 가볍게, 초기 지연을 두고, 외부 의존성은 확인하지 않는다.

## 퀴즈
1. 같은 Pod 안의 두 컨테이너가 모두 8080 포트를 쓰려 하면 어떻게 될까?
2. Dify `worker`를 `api`와 같은 Pod에 넣으면 어떤 문제가 생길까?
3. Pod가 `Exit Code 137`로 재시작됐다. 의심할 원인 두 가지는?
4. 네임스페이스만 나누면 `dify` Pod가 `archestra` Pod에 접속할 수 없을까?

<details><summary>정답</summary>

1. 두 번째 컨테이너가 포트 바인딩에 실패한다 (네트워크 네임스페이스 공유).
2. worker만 따로 늘릴 수 없고, 한쪽 장애/배포가 다른 쪽에 영향을 준다.
3. 메모리 한도 초과(OOMKilled), Liveness 실패 후 SIGKILL.
4. 아니다. 기본적으로 통신 가능하며, NetworkPolicy가 필요하다.
</details>

## 다음 시간 예고
Pod를 직접 만들면 노드가 죽을 때 같이 사라집니다. **Deployment**로 Dify api를 "항상 3개" 유지하고, 무중단으로 버전을 올려 봅니다.
