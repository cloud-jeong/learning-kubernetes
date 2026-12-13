# Day 8. Deployment: 무중단으로 앱 업데이트하기

> 책 범위: 9장 Deployments: updating applications declaratively
> 실습 코드: `../Chapter09/` (이 `education` 폴더 기준 경로)

## 학습 목표
1. Pod를 새 버전으로 바꾸는 여러 방법과 각각의 문제점을 설명할 수 있다.
2. Deployment로 롤링 업데이트를 하고, 진행 상황을 확인하고, 롤백할 수 있다.
3. maxSurge / maxUnavailable로 업데이트 속도를 조절할 수 있다.
4. minReadySeconds와 Readiness Probe로 잘못된 버전의 배포를 막을 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 7 복습 |
| 0:05–0:20 | 업데이트 방법 비교: 삭제 후 생성, 블루/그린, 롤링 |
| 0:20–0:30 | 옛날 방식: kubectl rolling-update (왜 사라졌나) |
| 0:30–0:50 | Deployment: 생성, 업데이트, 롤백, 속도 조절, 잘못된 버전 막기 |
| 0:50–0:55 | 휴식 |
| 0:55–1:25 | 실습: v1 → v2 → v3(버그) → 롤백 |
| 1:25–1:30 | 정리 & 퀴즈 |

---

## 1. Pod 업데이트하기 (9.1절)

![그림 9.1](./images/fig09_01.png)
*📖 Kubernetes in Action 그림 9.1 (p.251) — Kubernetes에서 실행되는 앱의 기본 구조: ReplicaSet이 Pod를 관리하고 Service가 앞에서 받는다*

v1을 v2로 바꾸는 두 가지 기본 방법:

### 1.1 옛 Pod를 모두 지우고 새 Pod 만들기
템플릿 이미지를 v2로 바꾸고 Pod를 지우면 컨트롤러가 v2로 다시 만듭니다.

![그림 9.2](./images/fig09_02.png)
*📖 Kubernetes in Action 그림 9.2 (p.252) — 템플릿을 바꾸고 옛 Pod를 지워 업데이트: 그 사이에 서비스가 중단된다*

→ 간단하지만 **잠깐 서비스가 중단**됩니다.

### 1.2 새 Pod를 먼저 띄우고 옛 Pod 지우기
**(a) 블루/그린**: v2 Pod를 모두 띄운 뒤, Service의 셀렉터를 v2로 한 번에 바꿈.

![그림 9.3](./images/fig09_03.png)
*📖 Kubernetes in Action 그림 9.3 (p.253) — Service의 셀렉터를 바꿔 트래픽을 옛 Pod에서 새 Pod로 한 번에 전환*

→ 중단은 없지만 **잠시 2배의 자원**이 필요.

**(b) 롤링 업데이트**: v2를 하나 늘리고 v1을 하나 줄이는 것을 반복.

![그림 9.4](./images/fig09_04.png)
*📖 Kubernetes in Action 그림 9.4 (p.254) — 두 개의 컨트롤러로 하는 롤링 업데이트: v2는 하나씩 늘리고, v1은 하나씩 줄인다*

→ 중단 없고 추가 자원도 적지만, **v1과 v2가 동시에 요청을 받는 시간**이 있음 → 앱이 두 버전 공존을 견딜 수 있어야 함.

---

## 2. 옛날 방식: kubectl rolling-update (9.2절)
책 9.2절은 `kubectl rolling-update kubia-v1 kubia-v2 --image=luksa/kubia:v2` 로 ReplicationController를 교체하는 방법을 설명합니다.

![그림 9.5](./images/fig09_05.png)
*📖 Kubernetes in Action 그림 9.5 (p.257) — rolling-update 시작 직후: kubia-v1 컨트롤러와 새 kubia-v2 컨트롤러*

![그림 9.6](./images/fig09_06.png)
*📖 Kubernetes in Action 그림 9.6 (p.258) — 롤링 업데이트 시작 시 kubectl이 Pod와 컨트롤러에 deployment 라벨을 추가해 둘을 구분*

![그림 9.7](./images/fig09_07.png)
*📖 Kubernetes in Action 그림 9.7 (p.259) — 롤링 업데이트 중에는 Service가 옛 Pod와 새 Pod 모두에 요청을 보낸다*

**이 방식이 사라진 이유**
1. kubectl이 사용자 몰래 **기존 Pod와 컨트롤러의 라벨을 수정**한다.
2. 업데이트 로직이 **클라이언트(kubectl)** 에서 실행된다 → 노트북이 꺼지거나 네트워크가 끊기면 **중간에 멈춘** 상태로 남는다.
3. "원하는 상태를 선언"하는 쿠버네티스 방식이 아니라 **명령형**이다.

> ⚠️ 최신 버전: `kubectl rolling-update` 는 제거되었습니다. 지금은 **Deployment + `kubectl rollout`** 을 씁니다. 그림은 개념 이해용으로만 보세요.

---

## 3. Deployment (9.3절)

### 3.1 구조
- Deployment는 **ReplicaSet을 만들고 관리**하는 상위 리소스입니다.
- 업데이트 로직이 **서버(컨트롤 플레인)** 에서 실행됩니다.

![그림 9.8](./images/fig09_08.png)
*📖 Kubernetes in Action 그림 9.8 (p.261) — Deployment → ReplicaSet → Pod. Deployment가 ReplicaSet을 만들고, ReplicaSet이 Pod를 관리한다*

```yaml
# Chapter09/kubia-deployment-v1.yaml (최신 apiVersion으로 수정)
apiVersion: apps/v1            # 책: apps/v1beta1
kind: Deployment
metadata:
  name: kubia
spec:
  replicas: 3
  selector:                    # apps/v1에서는 필수
    matchLabels:
      app: kubia
  template:
    metadata:
      labels:
        app: kubia
    spec:
      containers:
      - image: luksa/kubia:v1  # 응답: "This is v1 running in pod ..."
        name: nodejs
```

```bash
kubectl create -f kubia-deployment-v1.yaml --record     # ⚠️ --record는 deprecated
kubectl rollout status deployment kubia
kubectl get deploy,rs,po
# Pod 이름: kubia-<pod-template-hash>-<랜덤>   ← 해시가 템플릿 버전을 구분
```

### 3.2 업데이트: 템플릿만 바꾸면 끝
```bash
kubectl set image deployment kubia nodejs=luksa/kubia:v2
# 또는 kubectl edit / kubectl apply -f 수정한파일.yaml / kubectl patch
```

![그림 9.9](./images/fig09_09.png)
*📖 Kubernetes in Action 그림 9.9 (p.266) — Deployment의 Pod 템플릿 이미지를 v2로 바꾸면 자동으로 롤아웃이 시작된다*

![그림 9.10](./images/fig09_10.png)
*📖 Kubernetes in Action 그림 9.10 (p.267) — 롤링 업데이트 시작과 끝: 새 ReplicaSet이 늘어나고 옛 ReplicaSet은 0이 되지만 삭제되지 않는다*

**업데이트 전략**
| 전략 | 동작 |
|---|---|
| `RollingUpdate` (기본) | 하나씩 교체, 무중단 |
| `Recreate` | 옛 Pod를 모두 지우고 새로 만듦 (두 버전 공존 불가한 앱) |

> ⚠️ ConfigMap 내용만 바꾸면 롤아웃되지 **않습니다**. 템플릿(이미지, env, 어노테이션 등)이 바뀌어야 새 ReplicaSet이 생깁니다. 설정 변경 시에는 새 이름의 ConfigMap을 만들고 템플릿에서 참조를 바꾸거나 `kubectl rollout restart` 를 쓰세요.

### 3.3 롤백
```bash
kubectl set image deployment kubia nodejs=luksa/kubia:v3   # v3: 5번째 요청부터 500 에러
kubectl rollout undo deployment kubia                      # 직전 버전으로
kubectl rollout history deployment kubia                   # 리비전 목록
kubectl rollout undo deployment kubia --to-revision=1      # 특정 리비전으로
```

![그림 9.11](./images/fig09_11.png)
*📖 Kubernetes in Action 그림 9.11 (p.270) — 0으로 줄어든 옛 ReplicaSet들이 리비전 기록 역할을 한다 → 롤백 가능*

- `revisionHistoryLimit` (기본 10)개의 옛 ReplicaSet이 보관됩니다.
- CHANGE-CAUSE 기록: ⚠️ `--record` 대신 `kubectl annotate deployment kubia kubernetes.io/change-cause="v3 배포"`

### 3.4 롤아웃 속도 조절
| 속성 | 의미 | 기본값 |
|---|---|---|
| `maxSurge` | 원하는 개수보다 **최대 몇 개 더** 만들 수 있나 | 25% |
| `maxUnavailable` | 원하는 개수보다 **최대 몇 개 적게** 될 수 있나 | 25% |

![그림 9.12](./images/fig09_12.png)
*📖 Kubernetes in Action 그림 9.12 (p.272) — replicas=3, maxSurge=1, maxUnavailable=0: 항상 3개 이상 가용, 최대 4개까지*

![그림 9.13](./images/fig09_13.png)
*📖 Kubernetes in Action 그림 9.13 (p.272) — replicas=3, maxSurge=1, maxUnavailable=1: 최소 2개 가용으로 더 빠르게 교체*

### 3.5 일시 정지와 재개 (카나리 배포)
```bash
kubectl set image deployment kubia nodejs=luksa/kubia:v4
kubectl rollout pause deployment kubia     # 새 Pod 일부만 만든 상태에서 멈춤 → 일부 사용자만 v4
kubectl rollout resume deployment kubia    # 문제 없으면 계속
```
> 여러 변경을 한 번에 롤아웃하려고 pause → 여러 번 수정 → resume 할 수도 있습니다.

### 3.6 잘못된 버전이 퍼지는 것을 막기
**minReadySeconds**: 새 Pod가 Ready가 된 뒤 **이 시간 동안 문제없어야** "가용"으로 간주하고 다음으로 진행.
**Readiness Probe**와 함께 쓰면, 고장 난 버전은 롤아웃이 **자동으로 멈춥니다.**

```yaml
# Chapter09/kubia-deployment-v3-with-readinesscheck.yaml (일부)
spec:
  minReadySeconds: 10
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0        # 하나씩만 교체, 가용 Pod를 줄이지 않음
    type: RollingUpdate
  template:
    spec:
      containers:
      - image: luksa/kubia:v3
        name: nodejs
        readinessProbe:
          periodSeconds: 1
          httpGet:
            path: /
            port: 8080
```

![그림 9.14](./images/fig09_14.png)
*📖 Kubernetes in Action 그림 9.14 (p.277) — 새 Pod의 Readiness Probe가 실패하면 롤아웃이 멈추고, 옛 v2 Pod들이 계속 서비스한다*

- `progressDeadlineSeconds` (기본 600초) 안에 진행이 없으면 롤아웃 실패로 표시 (`kubectl rollout status` 에서 확인). 자동 롤백은 하지 않으므로 `rollout undo` 필요.

---

## 4. 실습 (30분)

```bash
cd ../Chapter09          # education 폴더에서 시작

# 1) v1 배포 + Service
cat <<'YAML' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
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
      - image: luksa/kubia:v1
        name: nodejs
YAML
kubectl expose deployment kubia --port=80 --target-port=8080
kubectl rollout status deployment kubia
kubectl get deploy,rs,po

# 2) 다른 터미널: 계속 요청 보내기
kubectl run loop --rm -it --image=busybox --restart=Never -- \
  sh -c 'while true; do wget -qO- kubia; sleep 1; done'

# 3) v2로 업데이트 (속도를 늦춰서 관찰)
kubectl patch deployment kubia -p '{"spec":{"minReadySeconds":10}}'
kubectl set image deployment kubia nodejs=luksa/kubia:v2
kubectl get rs -w                         # 새 RS 증가, 옛 RS 감소 → 루프 터미널에서 v1/v2 섞임

# 4) 버그 버전 v3 → 롤백
kubectl set image deployment kubia nodejs=luksa/kubia:v3
#   루프 터미널에서 "Some internal error has occurred" 확인
kubectl rollout undo deployment kubia
kubectl rollout history deployment kubia

# 5) Readiness Probe로 v3 배포 자동 차단 (책의 kubia-deployment-v3-with-readinesscheck.yaml 과 같은 내용)
cat <<'YAML' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubia
spec:
  replicas: 3
  minReadySeconds: 10
  selector:
    matchLabels:
      app: kubia
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: kubia
    spec:
      containers:
      - image: luksa/kubia:v3
        name: nodejs
        readinessProbe:
          periodSeconds: 1
          httpGet:
            path: /
            port: 8080
YAML
kubectl rollout status deployment kubia   # 진행이 멈춤 (Ctrl+C)
kubectl get po                            # 새 Pod 하나만 READY 0/1, v2는 그대로 서비스
kubectl rollout undo deployment kubia

# 정리
kubectl delete deployment kubia; kubectl delete svc kubia
```

---

## 정리
- 업데이트 방법: 삭제 후 생성(중단) / 블루-그린(자원 2배) / 롤링(두 버전 공존).
- `kubectl rolling-update` 는 클라이언트 측·명령형이라 제거 → **Deployment**.
- Deployment → ReplicaSet → Pod. 템플릿을 바꾸면 새 ReplicaSet으로 롤아웃, 옛 ReplicaSet은 리비전 기록.
- `kubectl rollout status / history / undo / pause / resume / restart`.
- `maxSurge`, `maxUnavailable` 로 속도 조절. **minReadySeconds + Readiness Probe** 로 나쁜 버전 차단.

## 퀴즈
1. Deployment와 ReplicaSet의 관계는?
2. 롤백이 가능한 이유는?
3. replicas=4, maxSurge=1, maxUnavailable=0 이면 롤아웃 중 Pod 수의 범위는?
4. ConfigMap만 수정했는데 Pod가 교체되지 않는다. 왜인가?
5. 고장 난 버전을 배포했는데 롤아웃이 멈추고 서비스는 정상이었다. 무엇 덕분인가?

<details><summary>정답</summary>

1. Deployment가 ReplicaSet을 만들고 관리하며, ReplicaSet이 Pod를 관리한다.
2. 옛 ReplicaSet이 삭제되지 않고 replicas=0으로 보관되기 때문.
3. 가용 Pod는 최소 4개, 전체 Pod는 최대 5개.
4. Pod 템플릿이 바뀌지 않았기 때문. ConfigMap은 템플릿 밖의 리소스다.
5. Readiness Probe(와 minReadySeconds, maxUnavailable=0). 새 Pod가 준비되지 않아 롤아웃이 진행되지 않았다.
</details>

## 다음 시간 예고
Pod마다 고유한 이름과 저장소가 필요한 데이터베이스 같은 앱은 어떻게 실행할까요? **StatefulSet**을 배웁니다.
