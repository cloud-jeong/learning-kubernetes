# Day 4. Pod를 살아 있게 유지하기: Probe, ReplicaSet, DaemonSet, Job

## 학습 목표

1. Liveness Probe로 "살아 있지만 고장 난" 컨테이너를 재시작하게 할 수 있다.
2. ReplicationController/ReplicaSet이 Pod 개수를 유지하는 원리(조정 루프)를 설명할 수 있다.
3. DaemonSet, Job, CronJob을 언제 쓰는지 구분할 수 있다.

## 1. Pod를 건강하게 유지하기 (4.1절)

### 1.1 Kubelet의 기본 재시작

컨테이너 프로세스가 **죽으면**(크래시) 그 노드의 Kubelet이 자동으로 재시작합니다.
그런데 프로세스는 살아 있는데 **응답을 못 하는 경우**(무한 루프, 데드락, 메모리 부족 오류 후 멈춤)는 어떻게 알까요?

### 1.2 Liveness Probe

Kubelet이 주기적으로 컨테이너를 **검사**하고, 실패하면 컨테이너를 재시작합니다.

| 방식         | 성공 조건                                 |
| ------------ | ----------------------------------------- |
| **HTTP GET** | 응답 코드 2xx / 3xx                       |
| **TCP 소켓** | 포트 연결 성공                            |
| **Exec**     | 컨테이너 안에서 실행한 명령의 종료 코드 0 |

```yaml
# Chapter04/kubia-liveness-probe-initial-delay.yaml
apiVersion: v1
kind: Pod
metadata:
  name: kubia-liveness
spec:
  containers:
    - image: luksa/kubia-unhealthy # 5번째 요청부터 500 에러를 내는 앱
      name: kubia
      livenessProbe:
        httpGet:
          path: /
          port: 8080
        initialDelaySeconds: 15 # 앱 시작 시간을 고려해 첫 검사를 늦춤
```

```bash
kubectl get po kubia-liveness      # RESTARTS 숫자가 늘어남
kubectl describe po kubia-liveness # Last State: Terminated, Exit Code: 137 (=128+9, SIGKILL)
```

**좋은 Liveness Probe 만들기**

- `/health` 같은 전용 엔드포인트를 만들고, **앱 내부만** 확인 (DB 같은 외부 의존성 X → 외부 장애로 내 앱이 계속 재시작됨).
- 가볍게. 1초 안에 응답.
- `initialDelaySeconds` 를 꼭 설정 (시작이 느린 앱은 최신 버전의 `startupProbe` 사용).
- 앱 안에서 재시도 로직을 넣지 말 것 — 실패 횟수는 `failureThreshold` 로 조정.

> ⚠️ 한계: Liveness Probe는 **Kubelet**이 수행합니다. **노드 자체가 죽으면** Kubelet도 죽으므로 아무것도 못 합니다. → 그래서 **컨트롤러**가 필요합니다.

### 1.3 컨테이너 종료 코드 상세

```
Containers:
  app:
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
      Started:      Sat, 19 Dec 2026 10:00:01 +0900
      Finished:     Sat, 19 Dec 2026 10:00:12 +0900
    Ready:          False
    Restart Count:  5
```

| 필드           | 의미                                                                               |
| -------------- | ---------------------------------------------------------------------------------- |
| **State**      | 컨테이너의 현재 상태 (Running / Waiting / Terminated)                              |
| **Last State** | **직전에 종료된** 컨테이너 정보. 재시작이 반복될 때 원인은 대부분 여기에 있다      |
| **Reason**     | Kubernetes·런타임이 붙인 사유 (Completed, Error, OOMKilled, ContainerCannotRun 등) |
| **Exit Code**  | 컨테이너 메인 프로세스(PID 1)의 종료 코드                                          |

1. 읽는 규칙

| 범위        | 의미                                       |
| ----------- | ------------------------------------------ |
| **0**       | 정상 종료                                  |
| **1 ~ 127** | 애플리케이션이 **스스로** 에러를 내고 종료 |
| **128 + N** | **시그널 N**을 받아 강제 종료              |

128보다 크면 128을 빼서 시그널 번호를 구합니다. 예: 137 − 128 = 9 → **SIGKILL**

2. 자주 보는 코드

| Exit Code | 시그널       | 의미                       | 주요 원인                                                                                                                                                                |
| --------- | ------------ | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **0**     | –            | 정상 종료                  | 작업 완료. 그런데 `restartPolicy: Always`(RC/RS/Deployment)면 계속 재시작되어 CrashLoopBackOff가 된다. 서버 프로세스가 포그라운드로 실행되지 않을 때 흔하다              |
| **1**     | –            | 일반 애플리케이션 에러     | 처리되지 않은 예외, 설정 오류, 의존 서비스 연결 실패                                                                                                                     |
| **2**     | –            | 셸 명령어 오용             | 스크립트 문법 오류, 잘못된 인자                                                                                                                                          |
| **126**   | –            | 실행 권한 없음             | 엔트리포인트에 `chmod +x` 누락                                                                                                                                           |
| **127**   | –            | 명령어를 찾을 수 없음      | `command`/`args` 오타, 이미지에 바이너리 없음, PATH 문제                                                                                                                 |
| **128**   | –            | 런타임 실행 실패 등        | Reason이 `ContainerCannotRun`/`StartError`로 함께 나오는 경우가 많다                                                                                                     |
| **130**   | SIGINT (2)   | Ctrl+C로 중단              | 주로 대화형 실행                                                                                                                                                         |
| **134**   | SIGABRT (6)  | 프로세스가 스스로 abort    | assert 실패, 라이브러리 내부 오류                                                                                                                                        |
| **137**   | SIGKILL (9)  | 강제 종료                  | ① **OOMKilled**(메모리 limit 초과) ② Liveness Probe 실패 후 grace period 안에 종료되지 않음 ③ `terminationGracePeriodSeconds` 초과 ④ 노드 리소스 압박으로 축출(eviction) |
| **139**   | SIGSEGV (11) | Segmentation fault         | 네이티브 코드 버그, 아키텍처가 맞지 않는 바이너리                                                                                                                        |
| **143**   | SIGTERM (15) | 종료 요청을 받고 정상 종료 | Pod 삭제, 스케일 다운, 롤링 업데이트. 대개 정상이다                                                                                                                      |
| **255**   | –            | 범위를 벗어난 종료 코드    | `exit -1` 등. 로그로 원인 확인                                                                                                                                           |

3. 137은 Reason과 함께 본다

원인이 여러 가지라서 Reason으로 구분해야 합니다.

- `Reason: OOMKilled` → 메모리 limit 초과. `resources.limits.memory`를 늘리거나 메모리 누수를 확인한다.
- `Reason: Error` → Liveness Probe 실패나 graceful shutdown 실패를 의심한다. `Events`에 `Liveness probe failed`가 있는지 확인한다.

4. 143과 137의 차이 (종료 흐름)

```
kubectl delete pod
   → SIGTERM 전송
   → 앱이 정리 작업 후 종료하면 Exit Code 143 (또는 앱이 직접 0으로 종료)
   → terminationGracePeriodSeconds(기본 30초)가 지나도 살아 있으면
   → SIGKILL 전송 → Exit Code 137
```

Pod를 삭제할 때마다 137이 나온다면 앱이 SIGTERM을 처리하지 못하는 것입니다. 셸 스크립트가 PID 1이라 시그널이 자식 프로세스에 전달되지 않는 경우가 대표적입니다. Dockerfile에서 shell form 대신 ENTRYPOINT exec 방식 - 예, ["node", "app.js"] - 을 사용하는 이유가 여기 있음.

5.  트러블슈팅

```bash
# 직전에 죽은 컨테이너의 로그 (재시작된 경우 필수)
kubectl logs <pod> --previous

# 종료 정보만 뽑아보기
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].lastState.terminated}'

# 관련 이벤트 (probe 실패, OOM, eviction 등)
kubectl get events --field-selector involvedObject.name=<pod>
```

> **요약:** Exit Code가 128 미만이면 앱 내부를 의심하고 로그를 봅니다. 128 이상이면 **누가 시그널을 보냈는지** 찾습니다. 그 단서는 Reason과 Events에 있습니다.

---

## 2. ReplicationController (4.2절)

### 2.1 하는 일

지정한 라벨 셀렉터에 맞는 Pod가 **항상 원하는 개수만큼** 실행되도록 보장합니다.

![그림 4.1](./images/fig04_01.png)
_📖 Kubernetes in Action 그림 4.1 (p.91) — 노드가 고장 나면, 컨트롤러가 관리하는 Pod만 다른 노드에 새로 만들어진다. 직접 만든 Pod A는 그냥 사라진다_

### 2.2 조정 루프 (Reconciliation Loop)

쿠버네티스 컨트롤러의 공통 동작 원리입니다. **"원하는 상태"와 "현재 상태"를 계속 비교해 맞춘다.**

![그림 4.2](./images/fig04_02.png)
_📖 Kubernetes in Action 그림 4.2 (p.92) — 셀렉터에 맞는 Pod를 찾는다 → 개수 비교 → 적으면 템플릿으로 생성, 많으면 삭제_

### 2.3 세 가지 구성요소

![그림 4.3](./images/fig04_03.png)
_📖 Kubernetes in Action 그림 4.3 (p.92) — ReplicationController의 세 요소: Pod 셀렉터(app=kubia), 복제본 수(3), Pod 템플릿_

```yaml
# Chapter04/kubia-rc.yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: kubia
spec:
  replicas: 3 # 원하는 개수
  selector:
    app: kubia # 어떤 Pod를 관리할지
  template: # 새로 만들 Pod의 모양
    metadata:
      labels:
        app: kubia # 셀렉터와 반드시 일치
    spec:
      containers:
        - name: kubia
          image: luksa/kubia
          ports:
            - containerPort: 8080
```

### 2.4 동작 확인

**Pod가 사라지면 → 새로 만든다**

![그림 4.4](./images/fig04_04.png)
_📖 Kubernetes in Action 그림 4.4 (p.96) — Pod 하나가 사라지면 컨트롤러가 개수가 부족한 것을 보고 새 Pod를 만든다_

**Pod의 라벨을 바꾸면 → 관리 대상에서 빠진다**

```bash
kubectl label pod <pod> app=foo --overwrite   # 이 Pod는 관리 대상에서 빠지고, 새 Pod가 하나 생김
```

![그림 4.5](./images/fig04_05.png)
_📖 Kubernetes in Action 그림 4.5 (p.100) — 라벨을 바꿔 Pod를 컨트롤러 범위에서 빼기. 디버깅할 때 유용 (문제 Pod를 격리해 두고 분석)_

**템플릿을 바꾸면 → 기존 Pod는 그대로, 새로 만드는 Pod부터 적용**

![그림 4.6](./images/fig04_06.png)
_📖 Kubernetes in Action 그림 4.6 (p.101) — 템플릿 변경은 이후에 만들어지는 Pod에만 적용된다. 기존 Pod를 지워야 새 버전이 생긴다_

**스케일링**

```bash
kubectl scale rc kubia --replicas=10
kubectl edit rc kubia      # spec.replicas 수정
```

**컨트롤러만 지우고 Pod는 남기기**

```bash
kubectl delete rc kubia --cascade=orphan
```

![그림 4.7](./images/fig04_07.png)
_📖 Kubernetes in Action 그림 4.7 (p.104) — --cascade=orphan으로 컨트롤러를 지우면 Pod는 관리자 없이 남는다_

---

## 3. ReplicaSet (4.3절)

ReplicationController의 **후속 버전**. 동작은 같고 **셀렉터가 더 강력**합니다.

```yaml
# Chapter04/kubia-replicaset.yaml (최신 apiVersion으로 수정)
apiVersion: apps/v1 # 책: apps/v1beta2
kind: ReplicaSet
metadata:
  name: kubia
spec:
  replicas: 3
  selector:
    matchLabels:
      app: kubia
  template:
    metadata:
      labels:
        app: kubia
    spec:
      containers:
        - name: kubia
          image: luksa/kubia
```

```yaml
# matchExpressions: In, NotIn, Exists, DoesNotExist
selector:
  matchExpressions:
    - key: app
      operator: In
      values: [kubia]
```

> 💡 실무에서는 ReplicaSet도 **직접 만들지 않습니다.** Deployment(Day 8)가 ReplicaSet을 만들어 관리합니다. 하지만 동작 원리는 꼭 알아야 합니다.

---

## 4. DaemonSet: 노드마다 Pod 하나 (4.4절)

로그 수집기, 모니터링 에이전트, kube-proxy처럼 **모든 노드(또는 일부 노드)에 정확히 하나씩** 실행해야 하는 경우.

![그림 4.8](./images/fig04_08.png)
_📖 Kubernetes in Action 그림 4.8 (p.108) — DaemonSet은 노드마다 Pod를 하나씩만 실행. ReplicaSet은 클러스터 전체에 흩어 놓는다_

- 노드가 추가되면 → 자동으로 Pod 생성. 노드가 빠지면 → 함께 삭제.
- **스케줄러를 거치지 않던** 시절도 있었지만 현재는 스케줄러를 사용합니다. 결과는 같음: 노드당 1개.
- `nodeSelector` 로 특정 노드에만 실행 가능.

![그림 4.9](./images/fig04_09.png)
_📖 Kubernetes in Action 그림 4.9 (p.110) — disk=ssd 라벨이 있는 노드에만 ssd-monitor DaemonSet의 Pod를 배치_

```yaml
# Chapter04/ssd-monitor-daemonset.yaml (apiVersion 최신화)
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: ssd-monitor
spec:
  selector:
    matchLabels:
      app: ssd-monitor
  template:
    metadata:
      labels:
        app: ssd-monitor
    spec:
      nodeSelector:
        disk: ssd
      containers:
        - name: main
          image: luksa/ssd-monitor
```

---

## 5. Job: 끝나는 작업 (4.5절)

ReplicaSet/DaemonSet의 Pod는 **계속 실행**되어야 합니다(끝나면 다시 시작). 반면 배치 작업처럼 **완료되면 끝나야** 하는 일은 Job을 씁니다.

![그림 4.10](./images/fig04_10.png)
_📖 Kubernetes in Action 그림 4.10 (p.113) — Job이 관리하는 Pod는 성공적으로 끝날 때까지 다시 스케줄된다. 직접 만든 Pod는 노드 장애 시 그냥 사라짐_

```yaml
# Chapter04/batch-job.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-job
spec:
  template:
    metadata:
      labels:
        app: batch-job
    spec:
      restartPolicy: OnFailure # Job은 Always 불가 (OnFailure 또는 Never)
      containers:
        - name: main
          image: luksa/batch-job # 2분 동안 작업 후 종료
```

| 필드                    | 의미                             |
| ----------------------- | -------------------------------- |
| `completions: 5`        | 성공해야 하는 Pod 수 (순차 실행) |
| `parallelism: 2`        | 동시에 실행할 Pod 수             |
| `activeDeadlineSeconds` | 최대 실행 시간                   |
| `backoffLimit`          | 실패 시 재시도 횟수 (기본 6)     |

## 6. CronJob: 정해진 시간에 Job 실행 (4.6절)

```yaml
# Chapter04/cronjob.yaml (최신 apiVersion)
apiVersion: batch/v1 # 책: batch/v1beta1
kind: CronJob
metadata:
  name: batch-job-every-fifteen-minutes
spec:
  schedule: "0,15,30,45 * * * *" # 분 시 일 월 요일 (리눅스 cron 형식)
  startingDeadlineSeconds: 15 # 예정 시각보다 15초 넘게 늦으면 실행 안 함
  jobTemplate:
    spec:
      template:
        metadata:
          labels:
            app: periodic-batch-job
        spec:
          restartPolicy: OnFailure
          containers:
            - name: main
              image: luksa/batch-job
```

> ⚠️ CronJob은 드물게 Job을 **두 번 만들거나 건너뛸 수 있습니다.** 작업은 여러 번 실행돼도 안전하게(멱등성) 만드세요.

### 컨트롤러 선택 요약

| 상황                        | 사용                              |
| --------------------------- | --------------------------------- |
| 웹 서버처럼 N개를 계속 실행 | ReplicaSet (실무: **Deployment**) |
| 노드마다 1개                | **DaemonSet**                     |
| 한 번 실행하고 끝           | **Job**                           |
| 주기적으로 실행             | **CronJob**                       |

---

## 7. 실습 (30분)

```bash
cd ../Chapter04          # education 폴더에서 시작

# 1) Liveness Probe
kubectl create -f kubia-liveness-probe-initial-delay.yaml
kubectl get po kubia-liveness -w        # 1~2분 후 RESTARTS 증가 (Ctrl+C로 종료)
kubectl describe po kubia-liveness | grep -A5 "Last State"
kubectl logs kubia-liveness --previous

# 2) ReplicationController
kubectl create -f kubia-rc.yaml
kubectl get rc,po --show-labels
kubectl delete po <pod 하나>  &&  kubectl get po    # 바로 새 Pod 생성
kubectl label po <pod 하나> app=foo --overwrite     # 관리 대상에서 빼기
kubectl get po -L app                               # 4개가 됨 (3개 + 빠진 1개)
kubectl scale rc kubia --replicas=5
kubectl delete rc kubia --cascade=orphan            # Pod는 남는다
kubectl get po                              # 새 Pod 없이 기존 Pod 3개를 관리

# 3) DaemonSet
sed 's#apps/v1beta2#apps/v1#' ssd-monitor-daemonset.yaml | kubectl apply -f -
kubectl get ds                                      # DESIRED 0 (disk=ssd 노드가 없음)
kubectl label node <워커노드> disk=ssd
kubectl get ds,po -o wide                           # 그 노드에 Pod 생김
kubectl label node <워커노드> disk=hdd --overwrite  # Pod 사라짐

# 4) Job
kubectl create -f batch-job.yaml
kubectl get jobs,po -w                              # 2분 후 COMPLETIONS 1/1, Pod Completed
kubectl logs job/batch-job
kubectl create -f multi-completion-parallel-batch-job.yaml
kubectl get po -w

# 정리
kubectl delete rs kubia; kubectl delete ds ssd-monitor; kubectl delete job --all; kubectl delete po --all
kubectl label node <워커노드> disk-
```

---

## 정리

- **Liveness Probe**: 살아 있지만 고장 난 컨테이너를 Kubelet이 재시작. 노드 장애는 못 막음.
- **ReplicationController/ReplicaSet**: 셀렉터 + 복제본 수 + 템플릿. 조정 루프로 개수 유지. 노드 장애 시 다른 노드에 재생성.
- Pod와 컨트롤러는 **라벨로만** 연결됨 → 라벨을 바꾸면 관계가 바뀜.
- **DaemonSet**: 노드당 1개 / **Job**: 완료되면 끝 / **CronJob**: 주기 실행.

## 퀴즈

1. Liveness Probe 실패 시 누가 무엇을 하나?
2. Liveness Probe에서 DB 연결까지 검사하면 생기는 문제는?
3. ReplicaSet의 템플릿 이미지를 v2로 바꾸면 기존 Pod는?
4. 로그 수집 에이전트를 모든 노드에 하나씩 띄우려면?
5. Job의 Pod에 `restartPolicy: Always`를 쓸 수 없는 이유는?

<details><summary>정답</summary>

1. 해당 노드의 Kubelet이 컨테이너를 재시작한다 (Pod는 그대로).
2. DB 장애 때 내 앱 컨테이너들이 모두 계속 재시작된다. 재시작해도 해결되지 않는다.
3. 그대로 v1. 새로 만드는 Pod부터 v2가 적용된다.
4. DaemonSet.
5. Job은 완료되면 끝나야 하는데, Always는 끝난 컨테이너를 다시 시작하기 때문.
</details>

## 다음 시간 예고

Pod가 여러 개고 계속 바뀌는데, 클라이언트는 어디로 접속해야 할까요? **Service**를 배웁니다.
