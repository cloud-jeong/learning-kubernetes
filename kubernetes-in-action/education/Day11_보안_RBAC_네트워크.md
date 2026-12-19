# Day 11. 보안: API 서버 접근 제어와 노드·네트워크 보안

## 학습 목표

1. 사용자(User)와 ServiceAccount의 차이를 안다.
2. Role / RoleBinding / ClusterRole / ClusterRoleBinding 으로 권한을 줄 수 있다.
3. securityContext로 컨테이너를 안전하게 실행할 수 있다 (non-root, 읽기 전용, capabilities).
4. NetworkPolicy로 Pod 간 트래픽을 제한할 수 있다.

---

## 1. 인증 (12.1절)

### 1.1 사용자와 그룹

| 종류               | 누구                  | 관리                                               |
| ------------------ | --------------------- | -------------------------------------------------- |
| **사용자 (User)**  | 사람 (kubectl 사용자) | 쿠버네티스 밖 (인증서, OIDC/SSO). User 리소스 없음 |
| **ServiceAccount** | **Pod 안의 앱**       | 쿠버네티스 리소스                                  |

내장 그룹: `system:unauthenticated`, `system:authenticated`, `system:serviceaccounts`, `system:serviceaccounts:<네임스페이스>`

### 1.2 ServiceAccount

- 네임스페이스마다 `default` ServiceAccount가 자동 생성되고, Pod는 지정하지 않으면 이것을 사용.
- Pod는 **같은 네임스페이스의 ServiceAccount 하나**만 쓸 수 있습니다.
- Day 7에서 본 토큰(`/var/run/secrets/kubernetes.io/serviceaccount/token`)이 바로 ServiceAccount의 신분증.

![그림 12.1](./images/fig12_01.png)
_📖 Kubernetes in Action 그림 12.1 (p.349) — Pod는 자기 네임스페이스의 ServiceAccount 하나와 연결된다. 여러 Pod가 같은 SA를 쓸 수 있지만 다른 네임스페이스의 SA는 쓸 수 없다_

```bash
kubectl create serviceaccount foo
```

```yaml
# Chapter12/curl-custom-sa.yaml (일부)
spec:
  serviceAccountName: foo
```

> 원칙: 앱마다 **전용 ServiceAccount**를 만들고 필요한 권한만 주세요. API 서버를 쓰지 않는 앱은 `automountServiceAccountToken: false`.

---

## 2. RBAC: 역할 기반 접근 제어 (12.2절)

### 2.1 개념

API 요청 = **"누가(subject) + 무엇에(resource) + 무엇을(verb: get, list, watch, create, update, delete…)"**.
RBAC는 "어떤 사용자가 어떤 동작을 해도 되는가"를 정합니다. 기본은 **모두 거부**, 허용만 추가(거부 규칙은 없음).

![그림 12.2](./images/fig12_02.png)
_📖 Kubernetes in Action 그림 12.2 (p.355) — Role은 "무엇을 할 수 있는지(권한)", RoleBinding은 "누가 그 Role을 갖는지"를 정한다_

### 2.2 네 가지 리소스

|           | 네임스페이스 범위 | 클러스터 범위          |
| --------- | ----------------- | ---------------------- |
| 권한 정의 | **Role**          | **ClusterRole**        |
| 권한 부여 | **RoleBinding**   | **ClusterRoleBinding** |

![그림 12.3](./images/fig12_03.png)
_📖 Kubernetes in Action 그림 12.3 (p.356) — Role과 RoleBinding은 네임스페이스에 속하고, ClusterRole과 ClusterRoleBinding은 속하지 않는다_

### 2.3 Role + RoleBinding

```yaml
# Chapter12/service-reader.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: foo
  name: service-reader
rules:
  - apiGroups: [""] # 코어 API 그룹 (Service는 코어)
    verbs: ["get", "list"]
    resources: ["services"] # 복수형!
```

![그림 12.4](./images/fig12_04.png)
_📖 Kubernetes in Action 그림 12.4 (p.358) — service-reader Role은 foo 네임스페이스의 Service를 get, list할 수 있게 한다. bar 네임스페이스는 불가_

```bash
kubectl create rolebinding test --role=service-reader --serviceaccount=foo:default -n foo
```

![그림 12.5](./images/fig12_05.png)
_📖 Kubernetes in Action 그림 12.5 (p.360) — RoleBinding이 default ServiceAccount와 service-reader Role을 묶는다_

RoleBinding은 **다른 네임스페이스의 ServiceAccount**도 대상으로 할 수 있습니다:

![그림 12.6](./images/fig12_06.png)
_📖 Kubernetes in Action 그림 12.6 (p.361) — foo의 RoleBinding에 bar 네임스페이스의 ServiceAccount를 추가: 둘 다 foo의 Service를 볼 수 있다_

### 2.4 ClusterRole + ClusterRoleBinding

노드, PV, 네임스페이스 같은 **클러스터 범위 리소스**나 `/healthz` 같은 비리소스 URL에 대한 권한은 ClusterRole로.

```bash
kubectl create clusterrole pv-reader --verb=get,list --resource=persistentvolumes
```

![그림 12.7](./images/fig12_07.png)
_📖 Kubernetes in Action 그림 12.7 (p.364) — RoleBinding으로 ClusterRole을 연결하면 클러스터 범위 리소스(PV)에는 접근할 수 없다_

![그림 12.8](./images/fig12_08.png)
_📖 Kubernetes in Action 그림 12.8 (p.365) — 클러스터 범위 리소스에 권한을 주려면 ClusterRole과 ClusterRoleBinding을 써야 한다_

### 2.5 조합 정리 (중요!)

![그림 12.9](./images/fig12_09.png)
_📖 Kubernetes in Action 그림 12.9 (p.369) — ClusterRoleBinding + ClusterRole(view) → 모든 네임스페이스의 리소스에 접근_

![그림 12.10](./images/fig12_10.png)
_📖 Kubernetes in Action 그림 12.10 (p.370) — RoleBinding + ClusterRole(view) → 그 RoleBinding의 네임스페이스 안에서만 접근_

| 원하는 것                                         | Role 종류   | Binding 종류       |
| ------------------------------------------------- | ----------- | ------------------ |
| 클러스터 범위 리소스 (Nodes, PV…)                 | ClusterRole | ClusterRoleBinding |
| **모든** 네임스페이스의 리소스                    | ClusterRole | ClusterRoleBinding |
| **특정** 네임스페이스의 리소스 (공통 정의 재사용) | ClusterRole | **RoleBinding**    |
| 특정 네임스페이스의 리소스                        | Role        | RoleBinding        |

### 2.6 기본 ClusterRole

| ClusterRole     | 권한                                                           |
| --------------- | -------------------------------------------------------------- |
| `view`          | 읽기 (Secret 제외)                                             |
| `edit`          | 수정 (Role/RoleBinding 제외)                                   |
| `admin`         | 네임스페이스 전체 관리 (ResourceQuota, 네임스페이스 자체 제외) |
| `cluster-admin` | 모든 것                                                        |

```bash
kubectl auth can-i list pods --as=system:serviceaccount:foo:default -n foo   # 권한 확인
```

> 원칙: **최소 권한**. 기본 SA에 권한을 주지 말고 앱별 SA를 만드세요. 그리고 탈취될 가능성을 늘 염두에 두세요.

---

## 3. 노드의 기능 사용 제한 (13.1–13.2절)

### 3.1 호스트 네임스페이스 사용 (위험!)

| 설정                 | 의미                                                          |
| -------------------- | ------------------------------------------------------------- |
| `hostNetwork: true`  | 노드의 네트워크를 그대로 사용 (노드의 모든 인터페이스가 보임) |
| `hostPort`           | 컨테이너 포트를 노드의 포트에 바인딩                          |
| `hostPID`, `hostIPC` | 노드의 프로세스 목록·IPC를 봄                                 |

![그림 13.1](./images/fig13_01.png)
_📖 Kubernetes in Action 그림 13.1 (p.376) — hostNetwork: true인 Pod는 자기 네트워크 네임스페이스 대신 노드의 네트워크를 사용한다_

![그림 13.2](./images/fig13_02.png)
_📖 Kubernetes in Action 그림 13.2 (p.378) — hostPort는 Pod가 있는 노드에서만 포트가 열리지만, NodePort Service는 모든 노드에서 열린다_

![그림 13.3](./images/fig13_03.png)
_📖 Kubernetes in Action 그림 13.3 (p.378) — hostPort를 쓰면 한 노드에 그 Pod를 하나만 스케줄할 수 있다 (포트 충돌)_

### 3.2 securityContext

```yaml
spec:
  securityContext: # Pod 수준 (모든 컨테이너)
    fsGroup: 555
  containers:
    - name: main
      image: alpine
      securityContext: # 컨테이너 수준
        runAsUser: 405 # 특정 UID로 실행
        runAsNonRoot: true # root면 실행 거부
        privileged: false # 노드 커널 전체 권한 (절대 일반 앱에 X)
        readOnlyRootFilesystem: true # 루트 파일시스템 쓰기 금지 (쓰기는 볼륨에만)
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"] # 리눅스 권한 전부 제거 후
          add: ["NET_BIND_SERVICE"] # 필요한 것만 추가
```

- 이미지가 root로 실행되면, 컨테이너 탈출 취약점이 있을 때 노드 전체가 위험합니다.

### 3.3 클러스터 차원의 강제: PodSecurityPolicy → Pod Security Admission (13.3절)

책은 **PodSecurityPolicy(PSP)** 로 위 설정을 강제하는 방법을 설명합니다.

> ⚠️ 최신 버전: PSP는 **1.25에서 제거**되었습니다. 대신 **Pod Security Admission** 을 네임스페이스 라벨로 켭니다.

```bash
kubectl label ns foo pod-security.kubernetes.io/enforce=restricted
#  privileged(제한 없음) / baseline(알려진 위험만 차단) / restricted(엄격)
```

> 더 세밀한 정책은 OPA Gatekeeper, Kyverno, ValidatingAdmissionPolicy를 씁니다.

---

## 4. NetworkPolicy: Pod 네트워크 격리 (13.4절)

기본적으로 모든 Pod는 서로 통신할 수 있습니다. NetworkPolicy로 **허용할 트래픽만** 지정합니다.

> 전제: NetworkPolicy를 지원하는 **CNI 플러그인**(Calico, Cilium 등)이 필요합니다. kind 기본 CNI(kindnet)는 최근 버전에서 지원합니다.

### 4.1 기본 거부

```yaml
# Chapter13/network-policy-default-deny.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {} # 이 네임스페이스의 모든 Pod
    # ingress 규칙이 없으므로 → 들어오는 트래픽 모두 거부
```

### 4.2 특정 Pod만 허용

```yaml
# Chapter13/network-policy-postgres.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-netpolicy
spec:
  podSelector:
    matchLabels:
      app: database # 보호할 대상
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: webserver # 이 Pod만 들어올 수 있음
      ports:
        - port: 5432
```

![그림 13.4](./images/fig13_04.png)
_📖 Kubernetes in Action 그림 13.4 (p.401) — app=webserver Pod만 app=database Pod의 5432 포트에 접속 가능. 다른 Pod와 다른 포트는 차단_

### 4.3 네임스페이스 단위로 허용

```yaml
ingress:
  - from:
      - namespaceSelector:
          matchLabels:
            tenant: manning
```

![그림 13.5](./images/fig13_05.png)
_📖 Kubernetes in Action 그림 13.5 (p.402) — tenant=manning 라벨이 있는 네임스페이스의 Pod만 shopping-cart Pod에 접속 가능_

- `ipBlock: {cidr: 192.168.1.0/24}` 로 IP 대역 지정, `egress` 로 나가는 트래픽 제한도 가능.

---

## 5. 실습 (25분)

```bash
cd ..                          # education 폴더에서 시작 → 예제 코드 루트

# ── RBAC ──────────────────────────────────────────
kubectl create ns foo; kubectl create ns bar
kubectl run test --image=luksa/kubectl-proxy -n foo
kubectl run test --image=luksa/kubectl-proxy -n bar
#   (kubectl-proxy 이미지: Pod 안에서 localhost:8001로 API 서버 접근)

kubectl exec -it test -n foo -- curl -s localhost:8001/api/v1/namespaces/foo/services
#   → 403 Forbidden (default SA는 권한 없음)

kubectl create -f Chapter12/service-reader.yaml -n foo
kubectl create role service-reader --verb=get --verb=list --resource=services -n bar
kubectl create rolebinding test --role=service-reader --serviceaccount=foo:default -n foo
kubectl exec -it test -n foo -- curl -s localhost:8001/api/v1/namespaces/foo/services   # 성공
kubectl exec -it test -n foo -- curl -s localhost:8001/api/v1/namespaces/bar/services   # 403

kubectl auth can-i list services --as=system:serviceaccount:foo:default -n foo   # yes
kubectl auth can-i list services --as=system:serviceaccount:foo:default -n bar   # no

# ClusterRole + RoleBinding vs ClusterRoleBinding
kubectl create rolebinding view-test --clusterrole=view --serviceaccount=foo:default -n foo
kubectl exec -it test -n foo -- curl -s localhost:8001/api/v1/namespaces/bar/pods | head -5  # 403
kubectl create clusterrolebinding view-test --clusterrole=view --serviceaccount=foo:default
kubectl exec -it test -n foo -- curl -s localhost:8001/api/v1/pods | head -5                 # 성공

# ── securityContext ──────────────────────────────
kubectl run pod-with-defaults --image alpine --restart Never -- sleep 999999
kubectl exec pod-with-defaults -- id                                  # uid=0(root)
kubectl apply -f Chapter13/pod-as-user-guest.yaml
kubectl exec pod-as-user-guest -- id                                  # uid=405(guest)
kubectl apply -f Chapter13/pod-with-readonly-filesystem.yaml
kubectl exec pod-with-readonly-filesystem -- touch /new-file          # Read-only file system
kubectl exec pod-with-readonly-filesystem -- touch /volume/newfile    # 볼륨은 쓰기 가능

# ── Pod Security Admission ───────────────────────
kubectl label ns bar pod-security.kubernetes.io/enforce=restricted
kubectl run bad --image=alpine -n bar -- sleep 999                    # 거부됨 (메시지 확인)

# ── NetworkPolicy ────────────────────────────────
kubectl run database --image=nginx --labels=app=database --port=80
kubectl run other --image=busybox --labels=app=other -- sleep 9999
DBIP=$(kubectl get po database -o jsonpath='{.status.podIP}')
kubectl exec other -- wget -qO- -T 3 $DBIP | head -3                  # 성공 (정책 없음)
cat <<'EOF' | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-netpolicy
spec:
  podSelector:
    matchLabels: {app: database}
  ingress:
  - from:
    - podSelector:
        matchLabels: {app: webserver}
    ports:
    - port: 80
EOF
kubectl exec other -- wget -qO- -T 3 $DBIP                            # 타임아웃 (차단)
kubectl run tmp --rm -it --image=busybox --labels=app=webserver --restart=Never -- wget -qO- -T 3 $DBIP | head -3  # 성공

# 정리
kubectl delete ns foo bar; kubectl delete clusterrolebinding view-test
kubectl delete po database other pod-with-defaults pod-as-user-guest pod-with-readonly-filesystem
kubectl delete networkpolicy db-netpolicy
```

---

## 정리

- 사람은 User(외부 관리), 앱은 **ServiceAccount**. Pod는 같은 네임스페이스의 SA 하나를 사용.
- RBAC: Role/ClusterRole = 권한, RoleBinding/ClusterRoleBinding = 부여. 허용만 있고 거부는 없음.
- **ClusterRole + RoleBinding** = 공통 권한 정의를 특정 네임스페이스에만 적용.
- securityContext: `runAsNonRoot`, `readOnlyRootFilesystem`, `capabilities.drop: [ALL]`, `privileged: false`.
- PSP는 제거됨 → **Pod Security Admission** (네임스페이스 라벨).
- NetworkPolicy: 기본 거부 + 필요한 것만 허용 (podSelector, namespaceSelector, ipBlock).

## 퀴즈

1. Pod가 다른 네임스페이스의 ServiceAccount를 쓸 수 있나?
2. 모든 네임스페이스의 Pod를 읽게 하려면 어떤 조합을 쓰나?
3. ClusterRole `view` 를 RoleBinding으로 `dev` 네임스페이스에 연결하면?
4. `readOnlyRootFilesystem: true` 인데 앱이 파일을 써야 한다면?
5. NetworkPolicy를 만들었는데 아무 효과가 없다. 의심할 것은?

<details><summary>정답</summary>

1. 쓸 수 없다. 같은 네임스페이스의 SA만 지정할 수 있다.
2. ClusterRole + ClusterRoleBinding.
3. dev 네임스페이스의 리소스만 읽을 수 있다.
4. 쓰기가 필요한 경로에 볼륨(emptyDir 등)을 마운트한다.
5. 클러스터의 CNI 플러그인이 NetworkPolicy를 지원하는지 (그리고 셀렉터 라벨이 맞는지).
</details>

## 다음 시간 예고

Pod에 CPU·메모리를 얼마나 줄지 정하고, 부하에 따라 **자동으로 늘리고 줄이는** 방법을 배웁니다.
