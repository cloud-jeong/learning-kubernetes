# Day 5. ConfigMap · Secret · Downward API · ServiceAccount · RBAC

> 교재 범위: ConfigMap/Secret (PDF p.69–84), Downward API·REST API (p.85–89), API 서버 보안 (p.131–138)
> 예제: Dify 공통 설정 ConfigMap·Secret, nginx 설정 파일 마운트 / Archestra `<release>-auth` Secret, MCP 오케스트레이터용 ServiceAccount·Role

## 학습 목표
1. 설정을 이미지에서 분리해야 하는 이유와 전달 방법(인자/환경변수/파일)을 설명할 수 있다.
2. ConfigMap·Secret을 환경변수와 볼륨으로 주입할 수 있다.
3. Downward API로 Pod 자신의 정보를 앱에 넘길 수 있다.
4. Pod 안에서 API 서버를 호출하는 원리(ServiceAccount 토큰)를 이해하고, RBAC으로 최소 권한을 설계할 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 4 복습 |
| 0:05–0:10 | 배경: ENTRYPOINT/CMD, 설정 전달 방법 |
| 0:10–0:30 | ConfigMap: 생성, 환경변수, 명령행 인자, 볼륨, subPath, 업데이트 |
| 0:30–0:45 | Secret: 생성, 주입, imagePullSecrets |
| 0:45–0:50 | 휴식 |
| 0:50–0:55 | Downward API, Pod 안에서 API 서버 호출 |
| 0:55–1:10 | ServiceAccount & RBAC – Archestra 오케스트레이터 |
| 1:10–1:25 | 실습 |
| 1:25–1:30 | 정리 |

---

## 1. 배경 (교재 p.70)

### 설정을 컨테이너에 전달하는 3가지 방법
1. 명령행 인자 (`args`)
2. 환경변수 (`env`)
3. 설정 파일 마운트 (볼륨)

> Dify·Archestra 모두 **12-Factor 앱**으로 대부분의 설정을 환경변수로 받습니다. (Dify: `DB_HOST`, `REDIS_HOST`, `VECTOR_STORE`… / Archestra: `ARCHESTRA_*`)

### ENTRYPOINT vs CMD ↔ command vs args
| Dockerfile | Pod spec | 의미 |
|---|---|---|
| `ENTRYPOINT` | `command` | 실행 파일 |
| `CMD` | `args` | 실행 파일에 넘길 인자 |

- **exec 형식** `ENTRYPOINT ["python", "app.py"]` 사용 권장 → 앱이 PID 1이 되어 **SIGTERM을 직접 받음** (Day 1 graceful shutdown과 연결!)
- shell 형식 `ENTRYPOINT python app.py` → `/bin/sh`가 PID 1이 되어 시그널이 앱에 전달되지 않을 수 있음.

---

## 2. ConfigMap (교재 p.71–79)

- key=value 설정을 담는 리소스. **같은 이름의 ConfigMap을 네임스페이스(dev/prod)별로 다르게** 두면 같은 매니페스트로 환경만 바꿔 배포 가능.

![ConfigMap을 환경변수·볼륨으로 전달](./images/p071.png)
*📖 교재 p.71 — ConfigMap을 환경변수·볼륨으로 전달*

### 2.1 생성 (p.72)

![--from-file / --from-literal로 ConfigMap 생성](./images/p072.png)
*📖 교재 p.72 — --from-file / --from-literal로 ConfigMap 생성*
```bash
kubectl -n dify create configmap dify-config \
  --from-literal=LOG_LEVEL=INFO \
  --from-literal=VECTOR_STORE=weaviate \
  --from-literal=WEAVIATE_ENDPOINT=http://dify-weaviate:8080 \
  --from-literal=CODE_EXECUTION_ENDPOINT=http://dify-sandbox:8194

kubectl -n dify create configmap dify-nginx --from-file=nginx.conf
kubectl -n dify create configmap dify-nginx --from-file=default.conf=./my-nginx.conf   # 키 이름 지정
kubectl -n dify create configmap dify-files --from-file=./config-dir/                  # 디렉터리 통째로
```

### 예제 5-1. Dify 공통 ConfigMap (YAML)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dify-config
  namespace: dify
data:
  LOG_LEVEL: INFO
  DB_HOST: dify-postgres
  DB_PORT: "5432"                 # 값은 항상 문자열
  DB_DATABASE: dify
  REDIS_HOST: dify-redis
  REDIS_PORT: "6379"
  VECTOR_STORE: weaviate
  WEAVIATE_ENDPOINT: http://dify-weaviate:8080
  CODE_EXECUTION_ENDPOINT: http://dify-sandbox:8194
  STORAGE_TYPE: s3
  CONSOLE_API_URL: https://dify.example.com
  APP_API_URL: https://dify.example.com
```

### 2.2 환경변수로 사용 (p.73)
```yaml
containers:
  - name: api
    image: langgenius/dify-api:1.4.0
    envFrom:                                  # ConfigMap 전체를 환경변수로 (api·worker 공통)
      - configMapRef: { name: dify-config }
    env:
      - name: MODE
        value: api
      - name: LOG_LEVEL                       # 특정 키만 골라서
        valueFrom:
          configMapKeyRef:
            name: dify-config
            key: LOG_LEVEL
            optional: true                    # ConfigMap이 없어도 기동 (p.73)
```
> `api`와 `worker`가 **같은 ConfigMap**을 `envFrom`으로 공유 → 설정 불일치 사고 방지.

### 2.3 명령행 인자로 사용 (p.74)
`args`에서 ConfigMap을 직접 참조할 수 없으므로 환경변수로 받은 뒤 `$(VAR)`로 참조.
```yaml
env:
  - name: CONCURRENCY
    valueFrom: { configMapKeyRef: { name: dify-config, key: CELERY_WORKER_AMOUNT } }
args: ["--concurrency", "$(CONCURRENCY)"]
```

### 2.4 볼륨으로 마운트 – 설정 파일 (p.75–78)

#### 예제 5-2. Dify nginx 설정 파일
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dify-nginx
  namespace: dify
data:
  default.conf: |
    server {
      listen 80;
      client_max_body_size 100M;
      location /console/api { proxy_pass http://dify-api:5001; }
      location /api         { proxy_pass http://dify-api:5001; }
      location /v1          { proxy_pass http://dify-api:5001; }
      location /            { proxy_pass http://dify-web:3000; }
    }
---
# Deployment 일부
containers:
  - name: nginx
    image: nginx:alpine
    volumeMounts:
      - name: conf
        mountPath: /etc/nginx/conf.d
        readOnly: true
volumes:
  - name: conf
    configMap:
      name: dify-nginx
      items:                          # 특정 키만 골라 파일명 지정 (p.78)
        - key: default.conf
          path: default.conf
```

#### ConfigMap 변경 시 동작 (p.76–77)
- 볼륨 마운트된 파일은 **자동 갱신**(수십 초~1분 지연). 심볼릭 링크 `..data`를 원자적으로 교체하는 방식.
- **환경변수로 주입한 값은 갱신되지 않음** → Pod 재시작 필요 (`kubectl rollout restart`).
- 파일이 바뀌어도 앱이 다시 읽어야 반영 (nginx는 `nginx -s reload`).
- 실무 패턴: Helm이 Pod 템플릿에 `checksum/config` 어노테이션 → ConfigMap 변경 시 자동 롤링 재시작.

#### subPath (p.79)
디렉터리에 마운트하면 **기존 파일이 가려진다.** `/etc`에 마운트하면 컨테이너가 망가짐!

![subPath로 파일 하나만 마운트 (기존 파일 유지)](./images/p079.png)
*📖 교재 p.79 — subPath로 파일 하나만 마운트 (기존 파일 유지)*
```yaml
volumeMounts:
  - name: conf
    mountPath: /etc/nginx/nginx.conf     # 파일 하나만
    subPath: nginx.conf
```
⚠️ subPath 마운트는 **ConfigMap이 바뀌어도 자동 갱신되지 않음.**

---

## 3. Secret (교재 p.80–84)

| 특징 | 설명 |
|---|---|
| 저장 형식 | **base64 인코딩** (암호화 아님!). `stringData`로 평문 입력 가능 |
| 크기 | 최대 1MB |
| 배포 | 그 Secret을 쓰는 Pod가 있는 **노드에만** 전달, 노드에선 tmpfs(메모리)에 저장 |
| etcd 저장 | 기본은 평문. **EncryptionConfiguration**으로 at-rest 암호화 설정 필요 |

![ServiceAccount 토큰 Secret이 볼륨으로 마운트되는 구조](./images/p080.png)
*📖 교재 p.80 — ServiceAccount 토큰 Secret이 볼륨으로 마운트되는 구조*

> ⚠️ base64는 누구나 디코딩 가능. Secret을 Git에 커밋하지 말 것 → External Secrets Operator, Sealed Secrets, Vault 사용. (Archestra도 `ARCHESTRA_SECRETS_MANAGER=VAULT` 옵션 제공)

### 예제 5-3. Dify Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: dify-secret
  namespace: dify
type: Opaque
stringData:                       # 평문으로 쓰면 저장 시 base64로 변환
  SECRET_KEY: sk-9f73s3ljTXVcMT3Blb3ljTqtsKiGHXVcMT3BlbkFJLK7U   # 세션/토큰 서명 키
  DB_USERNAME: postgres
  DB_PASSWORD: difyai123456
  REDIS_PASSWORD: difyai123456
  CODE_EXECUTION_API_KEY: dify-sandbox
```
```yaml
envFrom:
  - configMapRef: { name: dify-config }
  - secretRef:    { name: dify-secret }
```
```bash
kubectl -n dify get secret dify-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d   # 누구나 디코딩 가능함을 시연
```

### 예제 5-4. Archestra 인증 Secret
Archestra Helm 차트는 설치 시 `<release>-auth` Secret을 만들어 키를 보관합니다.

| 키 | 용도 |
|---|---|
| `auth-secret` | 인증 |
| `session-secret` | 세션 서명 (`ARCHESTRA_AUTH_SESSION_SECRET`) |
| `secrets-encryption-secret` | DB에 저장되는 MCP 자격증명 등 암호화 (`ARCHESTRA_SECRETS_ENCRYPTION_SECRET`) |

> 💬 함정: Argo CD처럼 `helm template`으로 렌더링하는 도구는 **매번 새 랜덤 키를 생성**하려 함 → 기존 세션·암호화 데이터가 깨짐. 그래서 `archestra.authSecret.existingSecretName`으로 **미리 만든 Secret을 지정**하도록 안내합니다.

```bash
kubectl -n archestra create secret generic archestra-auth \
  --from-literal=auth-secret=$(openssl rand -hex 32) \
  --from-literal=session-secret=$(openssl rand -hex 32) \
  --from-literal=secrets-encryption-secret=$(openssl rand -hex 32)
```

### 3.1 환경변수 vs 볼륨 (p.83)
- 환경변수는 **로그·크래시 덤프에 노출**되기 쉽고, 자식 프로세스에 상속된다.
- 보안상 **볼륨 파일 마운트가 더 안전.** (현실적으로 Dify/Archestra처럼 env만 지원하는 앱도 많음 → 최소한 RBAC으로 Secret 조회 권한을 막자)

![Secret을 환경변수로 전달 (secretKeyRef)](./images/p083.png)
*📖 교재 p.83 — Secret을 환경변수로 전달 (secretKeyRef)*

### 3.2 TLS Secret (p.81–82)

![ConfigMap(설정) + Secret(인증서)을 함께 쓰는 Pod](./images/p082.png)
*📖 교재 p.82 — ConfigMap(설정) + Secret(인증서)을 함께 쓰는 Pod*
```bash
kubectl -n dify create secret tls dify-tls --cert=tls.crt --key=tls.key
```
→ Day 3 Ingress의 `tls.secretName: dify-tls`. (실무는 cert-manager가 자동 발급·갱신)

### 3.3 imagePullSecrets (p.84)
사내 레지스트리에 미러링한 Dify 이미지를 받을 때:
```bash
kubectl -n dify create secret docker-registry harbor-cred \
  --docker-server=harbor.example.com --docker-username=robot$dify --docker-password=xxxx
```
```yaml
spec:
  imagePullSecrets:
    - name: harbor-cred
  containers:
    - image: harbor.example.com/langgenius/dify-api:1.4.0
```
> ServiceAccount에 `imagePullSecrets`를 붙여 두면 그 SA를 쓰는 모든 Pod에 자동 적용.

---

## 4. Downward API (교재 p.85–88)

Pod가 **자기 자신의 정보**(이름, ns, IP, 노드, 라벨, 리소스 요청량)를 앱에 전달받는 방법.

![Downward API: Pod 메타데이터를 환경변수·파일로](./images/p086.png)
*📖 교재 p.86 — Downward API: Pod 메타데이터를 환경변수·파일로*

```yaml
env:
  - name: POD_NAME
    valueFrom: { fieldRef: { fieldPath: metadata.name } }
  - name: POD_NAMESPACE
    valueFrom: { fieldRef: { fieldPath: metadata.namespace } }
  - name: POD_IP
    valueFrom: { fieldRef: { fieldPath: status.podIP } }
  - name: NODE_NAME
    valueFrom: { fieldRef: { fieldPath: spec.nodeName } }
  - name: MEMORY_LIMIT_MB
    valueFrom:
      resourceFieldRef: { containerName: worker, resource: limits.memory, divisor: 1Mi }
```

| 실제 활용 | 설명 |
|---|---|
| 로그/트레이스에 Pod 이름 | 어느 api Pod에서 에러가 났는지 추적 |
| Celery worker 이름 | `celery worker -n $(POD_NAME)` → Flower 모니터링에서 구분 |
| 메모리 limit 인식 | Node.js `--max-old-space-size`를 limit에 맞춤 (Archestra는 Node.js 기반) |
| Archestra 자기 ns 인식 | Helm이 `ARCHESTRA_ORCHESTRATOR_K8S_NAMESPACE`를 릴리스 ns로 설정 → MCP Pod를 자기 ns에 생성 |

라벨·어노테이션은 **볼륨**(`downwardAPI`)으로만 노출 가능하며, 변경 시 파일이 갱신됩니다(p.88).

---

## 5. Pod 안에서 API 서버 호출하기 (교재 p.89)

![Pod 안에서 SA 토큰으로 API 서버 호출](./images/p089.png)
*📖 교재 p.89 — Pod 안에서 SA 토큰으로 API 서버 호출*

```bash
# Pod 안에서
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
CACERT=/var/run/secrets/kubernetes.io/serviceaccount/ca.crt
curl --cacert $CACERT -H "Authorization: Bearer $TOKEN" \
  https://kubernetes.default.svc/api/v1/namespaces/archestra/pods
```
- 모든 Pod에는 ServiceAccount 토큰이 자동 마운트됨 (1.24+는 만료 시간이 있는 **projected 토큰**, 교재의 `default-token-xxxxx` Secret은 더 이상 자동 생성되지 않음).
- 위 호출은 대부분 **403 Forbidden** → 권한(RBAC)이 없기 때문. 이것이 바로 다음 주제.

### Archestra가 바로 이 방식으로 동작합니다
```
archestra-platform Pod
   └─ ARCHESTRA_ORCHESTRATOR_LOAD_KUBECONFIG_FROM_CURRENT_CLUSTER=true (Helm 기본)
       → 자기 Pod에 마운트된 SA 토큰으로 API 서버에 인증
       → "MCP 서버 Pod 생성/삭제", "유휴 MCP Pod 정리(hibernation, 기본 1800초)"
```

---

## 6. ServiceAccount & RBAC (교재 p.131–138)

### 6.1 인증(Authentication) – 누구인가?
| 주체 | 예 |
|---|---|
| 사람(User) | 운영자 `kubectl` (인증서, OIDC 토큰) |
| **ServiceAccount** | Pod 안의 앱. 이름: `system:serviceaccount:<ns>:<sa>` |
| 그룹 | `system:authenticated`, `system:serviceaccounts:<ns>` |

Pod에 `serviceAccountName`을 지정하지 않으면 해당 ns의 `default` SA 사용.

![Pod와 ServiceAccount의 관계 (같은 네임스페이스만)](./images/p133.png)
*📖 교재 p.133 — Pod와 ServiceAccount의 관계 (같은 네임스페이스만)*

### 6.2 인가(Authorization) – 무엇을 할 수 있나? RBAC 4종

| 리소스 | 범위 | 역할 |
|---|---|---|
| **Role** | 네임스페이스 | "무엇을(resources) 어떻게(verbs)" |
| **ClusterRole** | 클러스터 | 위와 같으나 클러스터 전체 또는 노드·PV 같은 클러스터 리소스 |
| **RoleBinding** | 네임스페이스 | Role/ClusterRole을 주체에게 **해당 ns 안에서** 부여 |
| **ClusterRoleBinding** | 클러스터 | ClusterRole을 **모든 ns에서** 부여 |

> 교재 p.135: RoleBinding이 **ClusterRole을 참조**할 수 있다 → 공통 권한 묶음(ClusterRole)을 정의해 두고 ns별로 재사용.

![RBAC: Role은 권한을, RoleBinding은 주체에 연결](./images/p134.png)
*📖 교재 p.134 — RBAC: Role은 권한을, RoleBinding은 주체에 연결*

![Role/RoleBinding(네임스페이스) vs ClusterRole/ClusterRoleBinding(클러스터)](./images/p135.png)
*📖 교재 p.135 — Role/RoleBinding(네임스페이스) vs ClusterRole/ClusterRoleBinding(클러스터)*

### 예제 5-5. Archestra MCP 오케스트레이터 권한 설계 (교육용 최소 권한 예)

> 실제 Helm 차트의 RBAC 내용은 차트 버전에 따라 다르므로 `helm template`으로 확인하세요. 아래는 "MCP 서버 Pod를 생성·관리하는 앱"에 필요한 **최소 권한을 설계하는 연습**입니다.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: archestra-platform
  namespace: archestra
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: mcp-orchestrator
  namespace: archestra                # MCP Pod를 만들 ns에서만
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch", "create", "delete"]
  - apiGroups: [""]
    resources: ["pods/log"]          # MCP 서버 로그 조회
    verbs: ["get"]
  - apiGroups: [""]
    resources: ["pods/attach", "pods/exec"]   # stdio 방식 MCP 서버와 통신하는 경우
    verbs: ["create", "get"]
  - apiGroups: [""]
    resources: ["services", "secrets"]
    verbs: ["get", "list", "create", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: archestra-mcp-orchestrator
  namespace: archestra
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: mcp-orchestrator
subjects:
  - kind: ServiceAccount
    name: archestra-platform
    namespace: archestra
---
# Deployment
spec:
  template:
    spec:
      serviceAccountName: archestra-platform
```

실제 Archestra 차트에서 볼 수 있는 RBAC 설계 포인트:
- **다른 ns의 리소스가 필요할 때**: `kube-dns-reader-rbac.yaml` — `kube-system` ns에 Role/RoleBinding을 만들어 `kube-dns` Service 한 개만 `get` 허용 (`resourceNames`로 대상을 하나로 좁힘). ClusterRole로 전체 권한을 주지 않는 좋은 예.
  ```yaml
  rules:
    - apiGroups: [""]
      resources: ["services"]
      resourceNames: ["kube-dns"]
      verbs: ["get"]
  ```
- **SA 분리**: 플랫폼용 SA, MCP 서버 Pod용 SA(`mcp-serviceaccount.yaml`), 마이그레이션 Job용 SA를 각각 둠. MCP 서버 Pod(외부 코드 실행)는 **API 권한이 없는 SA**를 써야 안전.
  ```yaml
  # MCP 서버 Pod용 SA – 토큰 마운트 자체를 끔
  apiVersion: v1
  kind: ServiceAccount
  metadata: { name: archestra-mcp-server, namespace: archestra }
  automountServiceAccountToken: false
  ```

> 💬 Dify와 비교: Dify의 api/worker는 쿠버네티스 API를 호출할 일이 없음 → **`automountServiceAccountToken: false`가 정답.** 특히 사용자 코드를 실행하는 `sandbox`는 토큰이 마운트되어 있으면 안 됨.

### 6.3 기본 ClusterRole (p.138)

![ClusterRoleBinding vs RoleBinding으로 ClusterRole 사용](./images/p137.png)
*📖 교재 p.137 — ClusterRoleBinding vs RoleBinding으로 ClusterRole 사용*

| ClusterRole | 권한 |
|---|---|
| `view` | 대부분 조회 (Secret, Role 제외) |
| `edit` | 대부분 수정 (Role/RoleBinding 제외) |
| `admin` | ns 내 전체 (ResourceQuota, ns 자체 제외) |
| `cluster-admin` | 전부 |

```bash
# AI 플랫폼 개발자에게 dify ns 조회 권한만
kubectl -n dify create rolebinding dev-view --clusterrole=view --user=alice
# 권한 확인
kubectl auth can-i create pods -n archestra --as=system:serviceaccount:archestra:archestra-platform
kubectl auth can-i get secrets -n dify --as=alice
```

---

## 7. 실습 (15분)

```bash
# 1) ConfigMap/Secret 만들고 envFrom 주입 확인
kubectl -n dify create configmap dify-config --from-literal=LOG_LEVEL=INFO --from-literal=VECTOR_STORE=weaviate
kubectl -n dify create secret generic dify-secret --from-literal=DB_PASSWORD=difyai123456
kubectl -n dify run envtest --image=busybox:1.36 --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"envtest","image":"busybox:1.36","command":["env"],
  "envFrom":[{"configMapRef":{"name":"dify-config"}},{"secretRef":{"name":"dify-secret"}}]}]}}'
kubectl -n dify logs envtest | grep -E 'LOG_LEVEL|VECTOR|DB_'

# 2) Secret이 "암호화가 아님"을 확인
kubectl -n dify get secret dify-secret -o yaml
echo ZGlmeWFpMTIzNDU2 | base64 -d

# 3) RBAC: SA로 Pod 목록 조회 시도 → 403 → Role 부여 → 성공
kubectl -n archestra create sa archestra-platform
kubectl auth can-i list pods -n archestra --as=system:serviceaccount:archestra:archestra-platform   # no
kubectl -n archestra create role mcp-orchestrator --verb=get,list,watch,create,delete --resource=pods
kubectl -n archestra create rolebinding archestra-mcp --role=mcp-orchestrator --serviceaccount=archestra:archestra-platform
kubectl auth can-i list pods -n archestra --as=system:serviceaccount:archestra:archestra-platform   # yes
kubectl auth can-i list pods -n dify      --as=system:serviceaccount:archestra:archestra-platform   # no (ns 범위)

# 4) 그 SA로 Pod 안에서 API 호출 (MCP Pod 생성 흉내)
kubectl -n archestra run orchestrator --rm -it --image=curlimages/curl \
  --overrides='{"spec":{"serviceAccountName":"archestra-platform"}}' -- sh
  TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
  curl -sk -H "Authorization: Bearer $TOKEN" https://kubernetes.default.svc/api/v1/namespaces/archestra/pods | head -20
  curl -sk -H "Authorization: Bearer $TOKEN" https://kubernetes.default.svc/api/v1/namespaces/dify/pods | head -5   # 403
```

---

## 정리
- 설정은 이미지 밖으로: 일반 설정은 ConfigMap, 민감 정보는 Secret. api·worker는 같은 ConfigMap을 공유.
- 볼륨 마운트는 자동 갱신, 환경변수와 subPath는 갱신 안 됨 → 재시작 필요.
- Secret은 base64일 뿐. etcd 암호화 + RBAC + 외부 시크릿 관리자.
- 랜덤 생성 Secret은 GitOps 도구에서 매번 바뀔 수 있음 → `existingSecret` 패턴 (Archestra).
- 쿠버네티스를 조작하는 앱(Archestra)은 전용 SA + **ns 범위 Role + 필요한 verbs만**. 그렇지 않은 앱(Dify)은 토큰 마운트 off.

## 퀴즈
1. `dify-config`의 `LOG_LEVEL`을 DEBUG로 바꿨는데 api 로그 레벨이 그대로다. 왜? 해결은?
2. Secret 값이 base64인데 왜 "Secret"이라고 부를까? 어떤 보호가 실제로 있나?
3. Archestra에 ClusterRoleBinding으로 `cluster-admin`을 주면 편한데 왜 안 될까?
4. Dify sandbox Pod에서 `automountServiceAccountToken: false`가 중요한 이유는?

<details><summary>정답</summary>

1. 환경변수는 Pod 시작 시점에만 주입됨. `kubectl rollout restart deploy/dify-api`.
2. RBAC으로 접근 제어, 필요한 노드에만 배포·tmpfs 저장, etcd 암호화 옵션, 출력 시 숨김 등 별도 취급. 내용 자체는 암호화가 아님.
3. 플랫폼이 탈취되면(혹은 MCP 서버 경유 공격) 클러스터 전체가 장악됨. 최소 권한 원칙.
4. 사용자 임의 코드가 실행되므로, 토큰이 있으면 쿠버네티스 API 공격 경로가 생김.
</details>

## 다음 시간 예고
`kubectl apply` 한 줄이 실행되면 내부에서 무슨 일이 일어날까? etcd·API 서버·스케줄러·kubelet의 협업, 그리고 컨테이너·네트워크 보안(SecurityContext, NetworkPolicy).
