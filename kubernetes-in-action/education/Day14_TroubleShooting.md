# Day 14. 트러블슈팅: 비정상 Pod의 원인 찾기

> 책 범위 밖의 보충 과정입니다. Day 1~13에서 배운 내용(Probe, Exit Code, Service, ConfigMap 등)을 바탕으로, Pod가 비정상일 때 원인을 찾는 순서와 도구를 정리합니다.

## 학습 목표

1. Pod 상태(STATUS)를 보고 어디부터 확인해야 할지 판단할 수 있다.
2. `describe`, `logs --previous`, `events`, `exec`로 원인을 좁혀 갈 수 있다.
3. 계속 죽는 컨테이너를 `command`/`args`를 `sleep`으로 바꿔 띄운 뒤 안에 들어가 직접 확인할 수 있다.
4. `kubectl debug`로 임시 컨테이너, Pod 복사본, 노드 디버그 Pod를 만들 수 있다.

---

## 1. 전체 흐름

```
kubectl get pod          → 상태(STATUS) 확인
   │
   ├─ Pending                  → describe의 Events (스케줄링, PVC, 리소스)
   ├─ ImagePullBackOff         → describe의 Events (이미지 이름, 태그, 레지스트리 인증)
   ├─ CrashLoopBackOff / Error → logs --previous, Exit Code
   ├─ Running인데 Ready가 아님 → Readiness Probe, 앱 내부
   └─ 로그만으로 모르겠다      → sleep으로 띄워서 직접 들어가 보기 (5장)
```

## 2. 기본 명령어 4가지

```bash
# 1) 상태, 재시작 횟수, 배치된 노드
kubectl get pod <pod> -o wide

# 2) 상세 정보: State, Last State, Exit Code, Events
kubectl describe pod <pod>

# 3) 로그
kubectl logs <pod>                     # 현재 컨테이너
kubectl logs <pod> --previous          # 직전에 죽은 컨테이너 ← CrashLoop일 때 필수
kubectl logs <pod> -c <container>      # 멀티 컨테이너 / initContainer
kubectl logs <pod> --all-containers

# 4) 이벤트 (시간순)
kubectl get events --sort-by=.lastTimestamp
kubectl get events --field-selector involvedObject.name=<pod>
```

> Exit Code를 읽는 법은 **Day04 부록 B**를 참고하세요. 128 미만이면 앱 내부 문제, 128 이상이면 시그널로 강제 종료된 것입니다.

## 3. 상태별 원인과 확인 포인트

| STATUS | 주요 원인 | 확인 방법 |
|---|---|---|
| **Pending** | 리소스 부족, nodeSelector/affinity/taint 불일치, PVC가 Bound되지 않음 | `describe`의 Events (`FailedScheduling`, `0/3 nodes are available...`) |
| **ImagePullBackOff / ErrImagePull** | 이미지 이름·태그 오타, private 레지스트리 인증(`imagePullSecrets`) 누락 | `describe`의 Events (`Failed to pull image`) |
| **CrashLoopBackOff** | 앱이 시작하자마자 죽음: 설정 오류, 환경변수나 파일 누락, 의존 서비스 연결 실패 | `logs --previous`, Exit Code |
| **OOMKilled** (Exit 137) | 메모리 limit 초과 | `describe`의 Last State Reason, `kubectl top pod` |
| **CreateContainerConfigError** | 참조한 ConfigMap이나 Secret, 또는 그 안의 key가 없음 | `describe`의 Events |
| **Init:CrashLoopBackOff** | initContainer 실패 | `logs <pod> -c <init-container>` |
| **Running, 0/1 Ready** | Readiness Probe 실패 | `describe`의 Events (`Readiness probe failed`), `exec`로 앱에 직접 요청 |
| **Running, 재시작 계속 증가** | Liveness Probe 실패 | `describe`의 Events (`Liveness probe failed`) |

## 4. 컨테이너 안으로 들어가기 (Running일 때)

```bash
kubectl exec -it <pod> -- sh          # bash가 없으면 sh
kubectl exec -it <pod> -c <container> -- sh

# 들어가서 확인할 것
env                                   # 환경변수 (ConfigMap/Secret이 제대로 들어왔나)
ls -l /etc/config /app                # 마운트된 파일, 권한
cat /etc/resolv.conf; nslookup <svc>  # DNS
wget -qO- localhost:8080/healthz      # 앱이 응답하나
ps aux                                # 어떤 프로세스가 떠 있나
```

컨테이너가 계속 죽는 상태(CrashLoopBackOff)에서는 `exec`할 시간이 없습니다. 이럴 때 다음 방법을 씁니다.

---

## 5. command/args를 sleep으로 바꿔서 띄우기

### 5.1 원리

```
원래:  ENTRYPOINT/CMD 실행 → 앱이 바로 죽음 → 재시작 → 또 죽음 (CrashLoop)
변경:  command를 sleep으로 덮어씀 → 컨테이너가 살아 있음 → exec로 들어감
       → 같은 환경(이미지, env, 볼륨, 네트워크, SA)에서 원래 명령을 직접 실행해 보며 에러 확인
```

- Pod spec의 `command`는 이미지의 **ENTRYPOINT**를, `args`는 **CMD**를 덮어씁니다 (Day07 2장).
- 컨테이너가 살아 있는 상태에서 **원래 시작 명령을 직접 실행**하면 에러 메시지를 바로 볼 수 있고, 파일이나 설정을 고쳐 가며 다시 시도할 수 있습니다.

### 5.2 ⚠️ 먼저 챙길 것

1. **Liveness Probe를 제거하세요.** 앱이 떠 있지 않으니 probe가 실패하고, Kubelet이 sleep 컨테이너를 계속 재시작합니다. startupProbe도 같습니다.
2. **`args`도 지우세요.** `command: ["sleep"]`에 원래 `args`가 남아 있으면 `sleep --config=...`처럼 실행되어 바로 실패합니다.
3. **이미지에 `sleep`과 `sh`가 있어야 합니다.** distroless나 scratch 이미지에는 없습니다. 이럴 때는 6장의 `kubectl debug` 임시 컨테이너를 쓰세요.
4. **운영 Deployment를 직접 고치지 않는 편이 좋습니다.** 롤링 업데이트가 일어나서 정상 Pod까지 교체됩니다. 가능하면 **복사본 Pod**로 하세요. 방법 A와 B가 복사본 방식입니다.

### 5.3 방법 A: `kubectl debug --copy-to` (권장)

```bash
# 원본 Pod를 복사하고, app 컨테이너의 command만 sleep으로 바꿔서 실행
kubectl debug <pod> --copy-to=<pod>-debug --container=<container> -- sleep 1d

kubectl exec -it <pod>-debug -- sh
# 다 쓰고 나면
kubectl delete pod <pod>-debug
```

- 원본 Pod와 Deployment는 그대로 두고, **같은 spec의 복사본**을 만듭니다.
- 복사본에서는 **라벨이 제거되므로** ReplicaSet이 입양하거나 Service가 트래픽을 보내지 않습니다.
- 최근 kubectl은 복사본에서 **probe도 기본으로 제거**합니다(`--keep-liveness`, `--keep-readiness` 등으로 유지할 수 있음). 구버전 kubectl이라면 `kubectl get pod <pod>-debug -o yaml`로 livenessProbe가 남아 있는지 확인하세요.

### 5.4 방법 B: YAML을 복사해서 직접 수정

```bash
kubectl get pod <pod> -o yaml > debug-pod.yaml
```

`debug-pod.yaml`을 다음처럼 고칩니다.

```yaml
metadata:
  name: myapp-debug          # 이름 변경
  # labels: 삭제              ← RS 입양, Service 라우팅 방지
  # ownerReferences: 삭제
  # uid, resourceVersion, creationTimestamp: 삭제
spec:
  containers:
  - name: app
    image: myapp:1.0
    command: ["sleep", "infinity"]   # ← 추가 (busybox 구버전이면 "3600")
    # args: 삭제
    # livenessProbe: 삭제
    # readinessProbe: 삭제해도 됨
  # nodeName: 삭제 (다른 노드에 배치돼도 될 때)
status: {}                   # ← 삭제
```

```bash
kubectl apply -f debug-pod.yaml
kubectl exec -it myapp-debug -- sh
```

### 5.5 방법 C: Deployment를 직접 patch (테스트 환경용)

```bash
kubectl patch deploy myapp --type=json -p='[
  {"op":"replace","path":"/spec/template/spec/containers/0/command","value":["sleep","infinity"]},
  {"op":"remove", "path":"/spec/template/spec/containers/0/args"},
  {"op":"remove", "path":"/spec/template/spec/containers/0/livenessProbe"}
]'
# ※ 없는 필드를 remove하면 patch 전체가 실패합니다. 해당 줄은 빼고 실행하세요.

kubectl exec -it deploy/myapp -- sh

# 원래대로 되돌리기 (Day08 롤백)
kubectl rollout undo deploy/myapp
```

`kubectl edit deploy myapp`으로 직접 고쳐도 됩니다.

### 5.6 들어가서 할 일

```bash
# 1) 원래 시작 명령 확인
#    Dockerfile의 ENTRYPOINT/CMD, 또는 원본 Pod spec의 command/args
kubectl get pod <원본pod> -o jsonpath='{.spec.containers[0].command} {.spec.containers[0].args}'

# 2) 컨테이너 안에서 그 명령을 직접 실행 → 에러가 화면에 바로 출력됨
/app/server --config=/etc/config/app.yaml
echo $?                         # Exit Code 확인

# 3) 의심 가는 곳 점검
env | sort                      # 환경변수 누락이나 오타
ls -l /etc/config /etc/secret   # 마운트 여부, 권한 (non-root로 실행되는지: id)
cat /etc/config/app.yaml        # 설정 내용
nslookup db-svc; nc -zv db-svc 5432   # 의존 서비스에 연결되나
df -h; ulimit -a                # 디스크, 리소스 제한
```

---

## 6. sleep을 쓸 수 없을 때: 임시 디버그 컨테이너

이미지에 셸이 없거나(distroless) Pod를 다시 만들지 않고 보고 싶을 때 씁니다.

```bash
# 실행 중인 Pod에 busybox 임시 컨테이너를 붙임 (Pod 재시작 없음)
kubectl debug -it <pod> --image=busybox --target=<container>
```

```bash
# --target을 주면 대상 컨테이너의 프로세스 네임스페이스를 공유함
ps aux                          # 대상 앱 프로세스가 보임
ls /proc/1/root/app             # 대상 컨테이너의 파일시스템 보기
```

- 네트워크(localhost)를 공유하므로 `wget localhost:8080`으로 앱을 직접 확인할 수 있습니다.
- 대상 컨테이너가 계속 죽는 경우에는 붙어 있을 시간이 짧습니다. 그럴 때는 5장의 sleep 방법이 낫습니다.
- busybox 대신 `nicolaka/netshoot` 이미지를 쓰면 tcpdump, dig, curl 같은 도구까지 쓸 수 있습니다.

## 7. 그래도 안 보이면: 노드 레벨

```bash
# 노드에 디버그 Pod 띄우기 (노드의 / 가 /host로 마운트됨)
kubectl debug node/<node> -it --image=busybox
chroot /host

# 노드에서 컨테이너 런타임 직접 확인
crictl ps -a
crictl logs <container-id>
journalctl -u kubelet --since "10 min ago"
```

> 노드 디버그 Pod는 `kubectl debug`가 자동으로 지우지 않습니다. 다 쓰고 나면 `kubectl get pod`로 `node-debugger-...` Pod를 찾아 삭제하세요.

## 8. 상황별 선택

| 상황 | 쓸 방법 |
|---|---|
| 원인이 로그에 찍힘 | `logs --previous` |
| Running인데 동작이 이상함 | `kubectl exec` |
| CrashLoop인데 로그만으로 모르겠음 | **sleep 복사본**: `kubectl debug --copy-to ... -- sleep 1d` |
| 셸 없는 이미지 | 임시 컨테이너: `kubectl debug --image=busybox --target=...` |
| Pending, 이미지 문제 | `describe`의 Events |
| 런타임이나 노드 의심 | `kubectl debug node/...`, `crictl`, `journalctl` |

---

## 9. 실습 (30분)

일부러 고장 낸 Pod를 만들고, 위 순서대로 원인을 찾아봅니다.

```bash
# 1) ImagePullBackOff: 없는 태그
kubectl run bad-image --image=nginx:no-such-tag
kubectl get pod bad-image
kubectl describe pod bad-image | tail -10      # Events에서 원인 확인

# 2) Pending: 너무 큰 리소스 요청
kubectl run too-big --image=busybox --overrides='{"spec":{"containers":[{"name":"too-big","image":"busybox","command":["sleep","3600"],"resources":{"requests":{"cpu":"100"}}}]}}'
kubectl describe pod too-big | grep -A3 Events   # FailedScheduling: Insufficient cpu

# 3) CreateContainerConfigError: 없는 ConfigMap 참조
kubectl run no-cm --image=busybox --overrides='{"spec":{"containers":[{"name":"no-cm","image":"busybox","command":["sleep","3600"],"envFrom":[{"configMapRef":{"name":"no-such-cm"}}]}]}}'
kubectl get pod no-cm
kubectl describe pod no-cm | tail -5
```

```bash
# 4) CrashLoopBackOff: 로그에 아무것도 안 남기고 죽는 앱
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: silent-crash
spec:
  replicas: 1
  selector:
    matchLabels:
      app: silent-crash
  template:
    metadata:
      labels:
        app: silent-crash
    spec:
      containers:
      - name: app
        image: busybox
        command: ["sh", "-c"]
        args: ["cat /etc/app/config.yaml > /dev/null 2>&1 || exit 3; sleep 3600"]
EOF

kubectl get pod -l app=silent-crash -w          # CrashLoopBackOff 확인 후 Ctrl+C
POD=$(kubectl get pod -l app=silent-crash -o name | head -1 | cut -d/ -f2)
kubectl logs $POD --previous                     # 로그가 비어 있음
kubectl describe pod $POD | grep -A5 "Last State" # Exit Code: 3

# sleep 복사본으로 띄워서 들어가기
kubectl debug $POD --copy-to=silent-debug --container=app -- sleep 1d
kubectl exec -it silent-debug -- sh
#   (컨테이너 안에서) 원래 명령을 직접 실행해 본다
#   cat /etc/app/config.yaml        → No such file or directory  ← 원인 발견
#   exit

# 정리
kubectl delete pod bad-image too-big no-cm silent-debug
kubectl delete deploy silent-crash
```

> 실습 4의 해결 방법: ConfigMap을 만들어 `/etc/app`에 볼륨으로 마운트하면 됩니다 (Day07).

---

## 정리

- **순서**: `get` → `describe`(Events, Exit Code) → `logs --previous` → `exec` → `debug`.
- **Pending, ImagePull, ConfigError**는 대부분 `describe`의 Events에 답이 있다.
- **CrashLoopBackOff**는 `logs --previous`와 Exit Code를 먼저 보고, 그래도 모르면 **command를 sleep으로 바꿔** 띄운 뒤 안에서 원래 명령을 직접 실행한다.
- sleep으로 띄울 때는 **Liveness Probe와 args를 제거**하고, 운영 Deployment 대신 **복사본(`kubectl debug --copy-to`)**을 쓴다.
- 셸이 없는 이미지는 **임시 디버그 컨테이너**(`kubectl debug --image=busybox --target=...`)로 본다.

## 퀴즈

1. CrashLoopBackOff인 Pod에서 `kubectl logs`가 비어 있다. 가장 먼저 시도할 옵션은?
2. command를 `sleep infinity`로 바꿨는데도 컨테이너가 계속 재시작된다. 가장 의심되는 원인은?
3. `command: ["sleep", "3600"]`만 추가하고 원래 `args: ["--port=8080"]`를 그대로 두면 어떻게 되나?
4. 운영 중인 Deployment를 직접 patch해서 sleep으로 바꾸면 어떤 문제가 생기나? 대신 무엇을 쓰나?
5. distroless 이미지라 `kubectl exec ... -- sh`가 실패한다. 어떻게 안을 들여다보나?

<details><summary>정답</summary>

1. `kubectl logs <pod> --previous` (직전에 죽은 컨테이너의 로그).
2. Liveness Probe(또는 startupProbe)가 남아 있다. 앱이 떠 있지 않으니 probe가 실패해서 Kubelet이 재시작한다.
3. `sleep 3600 --port=8080`처럼 실행되어 sleep이 잘못된 인자로 바로 실패한다. args도 지워야 한다.
4. 롤링 업데이트가 일어나 정상 Pod까지 모두 sleep 컨테이너로 교체되고 서비스가 중단된다. `kubectl debug <pod> --copy-to=... -- sleep 1d`로 복사본을 만든다.
5. `kubectl debug -it <pod> --image=busybox --target=<container>`로 임시 컨테이너를 붙인다. `/proc/1/root`로 대상 컨테이너의 파일시스템을 볼 수 있다.
</details>
