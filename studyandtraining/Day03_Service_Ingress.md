# Day 3. Service · DNS · Ingress · Readiness Probe

> 교재 범위: 3장 Service (PDF p.25–52)
> 예제: Dify `api` ↔ `sandbox` ↔ `ssrf-proxy` 내부 통신, Dify 경로 기반 Ingress, 외부 관리형 DB 연결 / Archestra 단일 포트 Service, `/ready`

## 학습 목표
1. Service가 왜 필요한지, 라벨 셀렉터와 Endpoints로 Pod를 찾는 원리를 설명할 수 있다.
2. ClusterIP / NodePort / LoadBalancer / ExternalName / Headless 서비스를 구분해 쓸 수 있다.
3. DNS 이름(FQDN)으로 다른 네임스페이스의 서비스를 호출할 수 있다.
4. Ingress로 하나의 진입점에서 경로/호스트별로 서비스를 분기할 수 있다.
5. Liveness와 Readiness의 차이를 설명할 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 2 복습 |
| 0:05–0:25 | Service 소개, 셀렉터·Endpoints, 서비스 검색(DNS) |
| 0:25–0:35 | 외부 서비스 연결 (수동 Endpoints, ExternalName) |
| 0:35–0:50 | 외부 노출: NodePort, LoadBalancer, Ingress |
| 0:50–0:55 | 휴식 |
| 0:55–1:05 | Readiness Probe, Headless Service |
| 1:05–1:25 | 실습 |
| 1:25–1:30 | 정리 |

---

## 1. Service가 필요한 이유 (교재 p.26–28)

- Pod는 **일회성**: 스케일 다운, 노드 장애, 배포 때마다 사라지고 새로 생긴다.
- Pod IP는 **스케줄된 뒤에야** 할당되므로 미리 알 수 없다.
- 여러 복제본이 있을 때 클라이언트가 각 Pod를 알 필요 없이 **하나의 고정 주소**로 접근해야 한다.

→ **Service = Pod 그룹의 단일 진입점 (고정 IP + DNS 이름 + 로드밸런싱)**

![내부·외부 클라이언트 모두 Service를 통해 접속](./images/p027.png)
*📖 교재 p.27 — 내부·외부 클라이언트 모두 Service를 통해 접속*

![Service는 라벨 셀렉터로 대상 Pod를 찾는다](./images/p028.png)
*📖 교재 p.28 — Service는 라벨 셀렉터로 대상 Pod를 찾는다*

```
 Dify api Pod ──▶  Service "dify-sandbox" (10.96.12.34:8194, 고정)
                        │  selector: component=sandbox
                        ├──▶ sandbox Pod 10.244.1.8
                        └──▶ sandbox Pod 10.244.2.3   (재생성되어 IP가 바뀌어도 자동 반영)
```

### 예제 3-1. Dify sandbox Service (ClusterIP)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: dify-sandbox
  namespace: dify
spec:
  type: ClusterIP              # 기본값: 클러스터 내부 전용
  selector:
    app: dify
    component: sandbox
  ports:
    - name: http
      port: 8194               # Service가 받는 포트
      targetPort: http         # Pod의 포트 "이름"으로 매핑 (p.31)
```
```yaml
# Pod 템플릿 쪽
ports:
  - name: http
    containerPort: 8194
```
> **targetPort를 이름으로** 지정하면 나중에 컨테이너 포트 번호가 바뀌어도 Service는 그대로 둘 수 있습니다.

![targetPort 숫자 매핑 vs 이름 매핑](./images/p031.png)
*📖 교재 p.31 — targetPort 숫자 매핑 vs 이름 매핑*

Dify api는 이 Service를 이렇게 사용합니다:
```yaml
env:
  - name: CODE_EXECUTION_ENDPOINT
    value: http://dify-sandbox:8194
```

### sessionAffinity (p.30)
- 기본: 요청마다 임의의 Pod로 분산.
- `sessionAffinity: ClientIP` → 같은 클라이언트 IP는 같은 Pod로.

![Service 요청 흐름과 sessionAffinity](./images/p030.png)
*📖 교재 p.30 — Service 요청 흐름과 sessionAffinity*
- 💬 Dify/Archestra는 세션을 Redis/DB에 저장하는 **무상태(stateless)** 설계라 affinity가 필요 없음. 이것이 수평 확장의 전제 조건!

---

## 2. 서비스 검색 (교재 p.32)

### 2.1 환경변수
Pod 시작 시점에 이미 존재하던 Service는 `DIFY_SANDBOX_SERVICE_HOST`, `DIFY_SANDBOX_SERVICE_PORT` 같은 환경변수로 주입됨. (Service가 나중에 생기면 반영 안 됨 → 잘 안 씀)

### 2.2 DNS (권장)
CoreDNS가 각 Pod의 `/etc/resolv.conf`에 등록되어 이름을 해석합니다.

| 형식 | 예 | 사용 조건 |
|---|---|---|
| `<svc>.<ns>.svc.cluster.local` | `dify-postgres.dify.svc.cluster.local` | 어디서나 (FQDN) |
| `<svc>.<ns>` | `archestra-platform.archestra` | 다른 네임스페이스에서 |
| `<svc>` | `dify-redis` | **같은 네임스페이스에서만** |

> 실제 예: Dify가 사내 MCP 서버를 쓰려고 Archestra MCP Gateway를 호출한다면
> `http://archestra-platform.archestra.svc.cluster.local:3000` (다른 네임스페이스 → ns까지 적어야 함)

> 참고: Archestra는 클러스터 도메인을 `ARCHESTRA_ORCHESTRATOR_K8S_CLUSTER_DOMAIN`(기본 `cluster.local`)으로 설정 — 클러스터마다 다를 수 있기 때문.

> ⚠️ Service IP로 `ping`은 안 됩니다. Service IP는 가상 IP라 TCP/UDP 포트에만 응답 (Day 6 kube-proxy).

---

## 3. 클러스터 외부 서비스에 연결 (교재 p.33–35)

### 3.1 Endpoints 이해
Service는 Pod에 직접 연결되지 않고, 중간의 **Endpoints**(현재는 EndpointSlice) 리소스가 실제 Pod IP 목록을 가집니다.

![Service와 Pod 사이의 Endpoints](./images/p033.png)
*📖 교재 p.33 — Service와 Pod 사이의 Endpoints*

```bash
kubectl -n dify get endpoints dify-sandbox
kubectl -n dify get endpointslices -l kubernetes.io/service-name=dify-sandbox
```

### 3.2 셀렉터 없는 Service + 수동 Endpoints
운영에서 Dify의 PostgreSQL을 **클러스터 밖 DB(VM, 온프렘)** 로 쓸 때:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: dify-postgres
  namespace: dify
spec:
  ports:
    - port: 5432          # selector 없음!
---
apiVersion: v1
kind: Endpoints
metadata:
  name: dify-postgres     # Service와 이름이 같아야 함
  namespace: dify
subsets:
  - addresses:
      - ip: 10.10.20.31   # 외부 DB 서버 IP
    ports:
      - port: 5432
```
→ 앱은 그냥 `DB_HOST=dify-postgres`. 나중에 DB를 클러스터 안으로 옮겨도 **앱 설정 변경 없음.**

![셀렉터 없는 Service + 수동 Endpoints로 외부 서버 연결](./images/p034.png)
*📖 교재 p.34 — 셀렉터 없는 Service + 수동 Endpoints로 외부 서버 연결*

### 3.3 ExternalName (DNS CNAME)
클라우드 관리형 DB(RDS 등)처럼 **도메인**이 있는 경우:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: archestra-db
  namespace: archestra
spec:
  type: ExternalName
  externalName: archestra-prod.abcdefg.ap-northeast-2.rds.amazonaws.com
```
→ `ARCHESTRA_DATABASE_URL=postgresql://user:pw@archestra-db:5432/archestra`
(Archestra 문서도 운영 환경은 번들 PostgreSQL 대신 관리형 DB 사용을 권장)

![ExternalName Service](./images/p035.png)
*📖 교재 p.35 — ExternalName Service*

---

## 4. 외부 클라이언트에 노출 (교재 p.36–46)

| 방식 | 동작 | 장단점 |
|---|---|---|
| **NodePort** | 모든 노드의 30000–32767 포트를 열어 Service로 전달 | 간단. 포트 번호가 지저분하고 노드 IP를 알아야 함 |
| **LoadBalancer** | NodePort + 클라우드 LB 자동 생성 | 서비스마다 LB 1개 → 비용↑ |
| **Ingress** | L7(HTTP) 라우팅. 하나의 IP/LB로 여러 서비스를 호스트·경로로 분기 | 실무 표준 |

![외부 클라이언트 → Service → Pod](./images/p036.png)
*📖 교재 p.36 — 외부 클라이언트 → Service → Pod*

### 4.1 NodePort / LoadBalancer

![NodePort Service 정의](./images/p037.png)
*📖 교재 p.37 — NodePort Service 정의*

![NodePort: 모든 노드의 같은 포트로 접속](./images/p038.png)
*📖 교재 p.38 — NodePort: 모든 노드의 같은 포트로 접속*

![LoadBalancer: 외부 LB → NodePort → Pod](./images/p040.png)
*📖 교재 p.40 — LoadBalancer: 외부 LB → NodePort → Pod*
```yaml
spec:
  type: NodePort          # 또는 LoadBalancer
  selector: { app: dify, component: web }
  ports:
    - port: 3000
      targetPort: 3000
      nodePort: 30300     # 생략 시 자동 할당
```

### 외부 연결의 특성 (p.41)
- NodePort로 들어온 요청은 **다른 노드의 Pod로 한 번 더 홉**할 수 있음.
- `externalTrafficPolicy: Local` → 요청을 받은 노드의 Pod로만 전달 (홉 제거 + **클라이언트 원본 IP 보존**). 대신 Pod 없는 노드로 온 요청은 실패하므로 LB 헬스체크와 함께 써야 함.

![externalTrafficPolicy: Local과 트래픽 분배](./images/p041.png)
*📖 교재 p.41 — externalTrafficPolicy: Local과 트래픽 분배*
- Archestra가 `ARCHESTRA_TRUST_PROXY` 설정을 두는 이유: LB/Ingress 뒤에서 실제 클라이언트 IP를 `X-Forwarded-For` 헤더로 판단하기 위함.

### 4.2 Ingress (p.42–46)

![Ingress 하나로 호스트/경로별 여러 Service 노출](./images/p042.png)
*📖 교재 p.42 — Ingress 하나로 호스트/경로별 여러 Service 노출*

![Ingress 동작 방식: DNS → Ingress 컨트롤러 → Pod](./images/p044.png)
*📖 교재 p.44 — Ingress 동작 방식: DNS → Ingress 컨트롤러 → Pod*

#### 예제 3-2. Dify Ingress – 경로 기반 분기
Dify는 원래 nginx 컨테이너가 하던 라우팅을 Ingress로 대체할 수 있습니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: dify
  namespace: dify
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"    # 문서 업로드
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600" # LLM 스트리밍(SSE) 응답
spec:
  ingressClassName: nginx
  tls:
    - hosts: [dify.example.com]
      secretName: dify-tls             # 인증서 Secret (p.46, Day 5)
  rules:
    - host: dify.example.com
      http:
        paths:
          - { path: /console/api, pathType: Prefix, backend: { service: { name: dify-api, port: { number: 5001 } } } }
          - { path: /api,         pathType: Prefix, backend: { service: { name: dify-api, port: { number: 5001 } } } }
          - { path: /v1,          pathType: Prefix, backend: { service: { name: dify-api, port: { number: 5001 } } } }
          - { path: /files,       pathType: Prefix, backend: { service: { name: dify-api, port: { number: 5001 } } } }
          - { path: /e,           pathType: Prefix, backend: { service: { name: dify-plugin-daemon, port: { number: 5002 } } } }
          - { path: /,            pathType: Prefix, backend: { service: { name: dify-web, port: { number: 3000 } } } }
```
> 가장 긴 경로가 우선 매칭됩니다. `/`는 마지막 안전망.

#### 예제 3-3. 호스트 기반 분기 – 하나의 Ingress 컨트롤러로 두 플랫폼

![하나의 Ingress에 경로·호스트별 규칙](./images/p045.png)
*📖 교재 p.45 — 하나의 Ingress에 경로·호스트별 규칙*
```yaml
rules:
  - host: dify.example.com
    http: { paths: [ { path: /, pathType: Prefix, backend: { service: { name: dify-web, port: { number: 3000 } } } } ] }
---
# archestra 네임스페이스의 별도 Ingress (Ingress는 같은 ns의 Service만 참조 가능)
rules:
  - host: archestra.example.com
    http: { paths: [ { path: /, pathType: Prefix, backend: { service: { name: archestra-platform, port: { number: 3000 } } } } ] }
```
> Archestra는 UI, API, LLM Proxy, MCP Gateway를 **모두 3000번 한 포트**로 제공 → Ingress 규칙이 단순. 라우팅 확인은 `curl https://archestra.example.com/openapi.json`.

---

## 5. Readiness Probe (교재 p.47–49)

| | Liveness | Readiness |
|---|---|---|
| 질문 | "살아 있나?" | "지금 요청 받을 준비 됐나?" |
| 실패 시 | **컨테이너 재시작** | **Service Endpoints에서 제외** (재시작 X) |
| 확인 대상 | 프로세스 자체 | 기동 완료, 의존성(DB/캐시) 연결, 종료 중 여부 |

![Readiness 실패 Pod는 Endpoints에서 제외](./images/p048.png)
*📖 교재 p.48 — Readiness 실패 Pod는 Endpoints에서 제외*

### 실제 예
- **Archestra `/ready`**: API가 준비되기 전, 그리고 **종료(shutdown) 중**에 `503` 반환 → 배포·축소 시 이 Pod로 새 요청이 가지 않음.
- **Weaviate** `/v1/.well-known/ready`: 인덱스 로딩이 끝나야 Ready.
- **Dify api**: 기동 직후 DB 연결 풀 준비 전엔 Ready가 아니어야 함.

```yaml
readinessProbe:
  httpGet: { path: /ready, port: 3000 }   # Archestra
  periodSeconds: 5
  failureThreshold: 2
```

> 교재 팁(p.48): 라벨로 수동 제외 — Service 셀렉터에 `enabled=true`를 넣어 두고, 특정 Pod에서 그 라벨을 지우면 트래픽에서 빠짐. (Day 2의 "라벨로 Pod 떼어내기"와 같은 원리)

---

## 6. Headless Service (교재 p.50–51)

`clusterIP: None` → 로드밸런싱용 가상 IP 없이, **DNS 조회 시 Pod IP 목록을 그대로** 반환.

![Headless Service (clusterIP: None)](./images/p050.png)
*📖 교재 p.50 — Headless Service (clusterIP: None)*

```yaml
apiVersion: v1
kind: Service
metadata:
  name: dify-weaviate-headless
  namespace: dify
spec:
  clusterIP: None
  selector: { app: dify, component: weaviate }
  ports: [ { port: 7946, name: gossip } ]
  publishNotReadyAddresses: true     # 클러스터 형성 전(준비 안 된) 피어도 서로 찾도록
```
- 용도: 각 Pod에 **직접** 붙어야 할 때 — DB 복제, 벡터 DB 클러스터 노드 간 통신(gossip).
- StatefulSet과 짝을 이뤄 `weaviate-0.dify-weaviate-headless`처럼 **Pod별 고정 DNS**를 제공 (Day 4).

---

## 7. 실습 (20분)

```bash
# 1) "sandbox" 역할 Deployment + Service
kubectl -n dify create deployment dify-sandbox --image=hashicorp/http-echo -- /http-echo -text="sandbox-ok" -listen=:8194
kubectl -n dify scale deploy/dify-sandbox --replicas=2
kubectl -n dify expose deploy/dify-sandbox --port=8194 --target-port=8194

kubectl -n dify get svc,endpoints dify-sandbox

# 2) 클러스터 내부에서 DNS로 호출 (api Pod 입장)
kubectl -n dify run client --rm -it --image=curlimages/curl -- sh
  curl -s dify-sandbox:8194
  curl -s dify-sandbox.dify.svc.cluster.local:8194
  nslookup dify-sandbox                     # (busybox 이미지에서)
  cat /etc/resolv.conf
  exit

# 3) 다른 네임스페이스에서 호출 → 짧은 이름은 실패, ns 붙이면 성공
kubectl -n archestra run client --rm -it --image=curlimages/curl -- sh -c \
  "curl -s -m 3 dify-sandbox:8194 || echo FAIL; curl -s dify-sandbox.dify:8194"

# 4) Pod 삭제 시 Endpoints 변화 관찰
kubectl -n dify get endpoints dify-sandbox -w &
kubectl -n dify delete po -l app=dify-sandbox --wait=false

# 5) Headless 비교
kubectl -n dify create service clusterip sandbox-headless --clusterip=None --tcp=8194:8194
kubectl -n dify patch svc sandbox-headless -p '{"spec":{"selector":{"app":"dify-sandbox"}}}'
kubectl -n dify run dns --rm -it --image=busybox:1.36 -- nslookup sandbox-headless   # Pod IP 2개
kubectl -n dify run dns --rm -it --image=busybox:1.36 -- nslookup dify-sandbox       # ClusterIP 1개

# 6) (선택) ingress-nginx 설치 후 예제 3-2 적용
```

---

## 정리
- Service = 라벨 셀렉터로 찾은 Pod들의 고정 진입점. 실체는 Endpoints(Slice).
- 같은 ns는 `svc`, 다른 ns는 `svc.ns`, 어디서나 `svc.ns.svc.cluster.local`.
- 외부 DB는 셀렉터 없는 Service+Endpoints 또는 ExternalName으로 **추상화** → 앱 설정 불변.
- 외부 노출은 실무에선 Ingress. LLM 서비스는 업로드 크기·스트리밍 타임아웃 설정 주의.
- Liveness 실패 = 재시작, Readiness 실패 = 트래픽 제외.

## 퀴즈
1. `dify` ns의 Pod에서 `archestra-platform:3000`을 호출하면?
2. Archestra Pod가 종료될 때 `/ready`가 503을 먼저 반환하는 이유는?
3. Dify 문서 업로드가 Ingress에서 `413` 에러로 실패한다. 무엇을 조정?
4. Headless Service는 언제 쓰나?

<details><summary>정답</summary>

1. DNS 해석 실패 (`dify` ns에서 찾음). `archestra-platform.archestra:3000`을 써야 함.
2. Endpoints에서 먼저 빠져 새 요청이 오지 않게 하고, 진행 중인 요청만 마무리(graceful shutdown)하기 위해.
3. Ingress 컨트롤러의 요청 본문 크기 제한 (`proxy-body-size`).
4. 로드밸런싱 대신 개별 Pod에 직접 연결해야 할 때 (StatefulSet 피어 발견, DB 복제).
</details>

## 다음 시간 예고
Dify에 업로드한 문서와 PostgreSQL 데이터는 Pod가 재시작되면 어떻게 될까요? → **Volume, PV/PVC, StatefulSet**
