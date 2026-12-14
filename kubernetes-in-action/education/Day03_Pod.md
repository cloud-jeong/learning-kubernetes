# Day 3. Pod: 쿠버네티스의 기본 단위

> 책 범위: 3장 Pods: running containers in Kubernetes
> 실습 코드: `../Chapter03/` (이 `education` 폴더 기준 경로)

## 학습 목표
1. Pod가 왜 필요한지, 언제 컨테이너를 한 Pod에 묶어야 하는지 설명할 수 있다.
2. YAML로 Pod를 정의하고 생성·조회·삭제할 수 있다.
3. 라벨과 라벨 셀렉터로 Pod를 분류·선택할 수 있다.
4. 어노테이션과 네임스페이스의 용도를 안다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 2 복습 |
| 0:05–0:25 | Pod 개념: 왜 Pod인가, Pod 안의 컨테이너, 묶는 기준 |
| 0:25–0:40 | YAML로 Pod 만들기, 로그, 포트 포워딩 |
| 0:40–0:50 | 라벨·셀렉터·어노테이션·네임스페이스 |
| 0:50–0:55 | 휴식 |
| 0:55–1:25 | 실습 |
| 1:25–1:30 | 정리 & 퀴즈 |

---

## 1. Pod 소개 (3.1절)

### 1.1 Pod란
- **함께 배치되는 컨테이너들의 그룹**이자 쿠버네티스의 **가장 작은 배포 단위**.
- 한 Pod의 모든 컨테이너는 **항상 같은 노드**에서 실행됩니다. Pod가 여러 노드에 걸치는 일은 없습니다.

![그림 3.1](./images/fig03_01.png)
*📖 Kubernetes in Action 그림 3.1 (p.56) — Pod의 모든 컨테이너는 같은 노드에서 실행된다. Pod는 두 노드에 걸치지 않는다*

### 1.2 왜 컨테이너 하나에 여러 프로세스를 넣지 않나?
- 컨테이너는 **프로세스 하나**를 실행하도록 설계되었습니다.
- 컨테이너 런타임이 직접 지켜보는 것은 **PID 1 프로세스 하나뿐**입니다. 그 안에서 띄운 다른 프로세스가 죽어도 런타임은 알지 못하고, 다시 띄워 주지도 않습니다.
- 로그도 표준 출력(stdout) 하나로 모입니다. 프로세스가 여럿이면 로그가 섞여 어느 프로세스의 로그인지 구분하기 어렵습니다.
- 그래서 "밀접하게 협력하는 프로세스들"을 **여러 컨테이너로 나누고, Pod로 묶습니다.**

> 💬 **강의 포인트:** "컨테이너를 나누면 격리는 좋아지지만, 원래 한 서버에서 같이 돌던 프로세스처럼 붙어 있어야 하는 경우가 있습니다. 이 둘을 동시에 만족시키는 단위가 Pod입니다."

### 1.3 같은 Pod의 컨테이너가 공유하는 것
| 공유하는 것 | 의미 |
|---|---|
| **네트워크 (IP, 포트 공간)** | 같은 IP 사용 → 서로 `localhost`로 통신. 포트 번호가 겹치면 안 됨 |
| 호스트 이름(UTS), IPC | 같은 호스트 이름 |
| **볼륨** (선언한 경우) | 파일 공유 (Day 6) |
| 공유하지 않는 것 | **파일시스템**은 기본적으로 각자 따로 (이미지가 다르므로) |

### 1.4 Pod 간 네트워크: 평평한(flat) 네트워크
모든 Pod는 서로 **NAT 없이 IP로 직접** 통신할 수 있습니다. 어느 노드에 있든 상관없습니다. 마치 같은 LAN에 연결된 컴퓨터들처럼.

![그림 3.2](./images/fig03_02.png)
*📖 Kubernetes in Action 그림 3.2 (p.58) — 각 Pod는 라우팅 가능한 IP를 받고, 다른 모든 Pod는 그 IP로 해당 Pod를 본다*

### 1.5 컨테이너를 Pod로 묶는 기준
**질문 3개**를 던져 보세요.
1. 같은 호스트에서 **반드시 함께** 실행되어야 하나?
2. 둘을 **하나의 단위**로 봐야 하나, 아니면 독립적인가?
3. 함께 **확장(scale)** 되어야 하나, 따로 확장되어야 하나?

> 예) 프론트엔드 웹 서버 + 백엔드 DB → **따로**. 서로 다른 노드에 놓을 수 있어야 자원을 잘 쓰고, 확장 비율도 다르기 때문.

![그림 3.3](./images/fig03_03.png)
*📖 Kubernetes in Action 그림 3.3 (p.59) — Pod에는 강하게 결합된 컨테이너를 넣는다. 보통 주 컨테이너 1개 + 이를 돕는 사이드카 컨테이너*

![그림 3.4](./images/fig03_04.png)
*📖 Kubernetes in Action 그림 3.4 (p.60) — 컨테이너 하나에 여러 프로세스를 넣지 말고, 필요 없다면 Pod 하나에 여러 컨테이너도 넣지 말 것*

### 1.6 보충: 쿠버네티스는 왜 컨테이너가 아니라 Pod를 다루나?
지금까지 내용을 한 번에 정리합니다. 수강생이 자주 묻는 질문이니 이 표로 마무리하세요.

| 이유 | 설명 | 관련 그림 |
|---|---|---|
| **① 프로세스 하나 = 컨테이너 하나** | PID 1만 관리되고 로그도 하나로 섞이므로, 협력하는 프로세스도 컨테이너를 나눠야 함 (1.2) | 그림 3.4 |
| **② 나눈 컨테이너를 "한 호스트"처럼 묶기** | 네트워크·UTS·IPC namespace와 볼륨을 공유하고, **항상 같은 노드**에 함께 배치됨 (1.3) | 그림 3.1, 3.3 |
| **③ IP 단위** | IP가 컨테이너마다가 아니라 **Pod마다 하나**. 그래서 "모든 Pod가 NAT 없이 통신"하는 단순한 네트워크 모델이 가능함 (1.4) | 그림 3.2 |
| **④ 스케일링 단위** | 늘리고 줄이는 단위가 Pod. 그래서 따로 확장할 것은 Pod를 나눔 (1.5) | 그림 3.3 |
| **⑤ 생명주기 단위** | Pod 안 컨테이너는 함께 생성·삭제되고, 재시작 정책·헬스체크·리소스 요청을 Pod 스펙 하나에서 정의함 | — |
| **⑥ 런타임 독립** | 쿠버네티스 API는 Docker·containerd 같은 런타임이 아니라 Pod라는 추상화를 다룸. 실제로 런타임이 Docker → containerd로 바뀌었을 때도 사용자 YAML은 그대로였음 | — |

**구현은 어떻게? → pause 컨테이너**
- Pod를 만들면 노드에 **pause(infra) 컨테이너**가 먼저 뜹니다. 이 컨테이너는 아무 일도 하지 않고 **namespace만 잡고 있습니다**.
- 앱 컨테이너들은 pause 컨테이너의 namespace에 참여합니다. 그래서 앱 컨테이너가 재시작되어도 **Pod의 IP는 바뀌지 않습니다**.
- 자세한 내용은 Day 10(쿠버네티스 내부 구조)에서 다룹니다.

```bash
# (참고) 노드에서 pause 컨테이너 확인 — containerd 환경
sudo crictl pods                                   # Pod 샌드박스(= pause 컨테이너) 목록
sudo ctr -n k8s.io containers ls | grep pause      # pause 이미지로 뜬 컨테이너 확인
```

> 📌 **한 줄 요약:** 컨테이너는 **프로세스 하나를 격리**하는 단위이고, Pod는 컨테이너들을 묶어 **논리적인 호스트 하나**를 만드는 단위입니다. 쿠버네티스는 이 논리적 호스트를 스케줄링하고 관리합니다.

---

## 2. YAML로 Pod 만들기 (3.2절)

### 2.1 Pod 정의의 구조
```yaml
# Chapter03/kubia-manual.yaml
apiVersion: v1            # API 버전
kind: Pod                 # 리소스 종류
metadata:                 # 이름, 네임스페이스, 라벨, 어노테이션
  name: kubia-manual
spec:                     # 원하는 상태 (컨테이너, 볼륨 등)
  containers:
  - image: luksa/kubia
    name: kubia
    ports:
    - containerPort: 8080
      protocol: TCP
```
- 대부분의 쿠버네티스 객체는 **metadata / spec / status** 세 부분으로 되어 있습니다. `status`는 쿠버네티스가 채우는 현재 상태(읽기 전용).
- `containerPort`는 **정보 제공용**입니다. 적지 않아도 포트는 열립니다. 하지만 적어 두면 문서 역할을 하고, 이름을 붙여 쓸 수 있습니다.

> 💡 필드가 무슨 뜻인지 모르겠으면: `kubectl explain pod.spec.containers`

### 2.2 생성·조회
```bash
kubectl create -f kubia-manual.yaml
kubectl get pod kubia-manual -o yaml    # 전체 정의 + status
kubectl get pods
```

### 2.3 로그
```bash
kubectl logs kubia-manual
kubectl logs kubia-manual -c kubia      # 컨테이너가 여러 개면 -c로 지정
kubectl logs kubia-manual --previous    # 이전(죽은) 컨테이너의 로그
```
> 컨테이너 로그는 노드에 저장되며 **Pod가 삭제되면 함께 사라집니다.** 클러스터 전체 로그 수집은 Day 13에서.

### 2.4 포트 포워딩으로 테스트
Service 없이 특정 Pod에 바로 접속해 보고 싶을 때:
```bash
kubectl port-forward kubia-manual 8888:8080
curl localhost:8888
```

![그림 3.5](./images/fig03_05.png)
*📖 Kubernetes in Action 그림 3.5 (p.67) — kubectl port-forward를 쓸 때: curl → 내 PC의 kubectl(8888) → API 서버 → Pod(8080)*

---

## 3. 라벨로 Pod 정리하기 (3.3–3.4절)

### 3.1 문제: Pod가 너무 많다
마이크로서비스가 늘어나면 Pod가 수백 개가 됩니다. 정리 없이는 무엇이 무엇인지 알 수 없습니다.

![그림 3.6](./images/fig03_06.png)
*📖 Kubernetes in Action 그림 3.6 (p.68) — 분류되지 않은 마이크로서비스 Pod들*

### 3.2 라벨 (Label)
- 리소스에 붙이는 **임의의 key=value 태그**. 하나의 리소스에 여러 개 가능.
- 예: `app=ui`, `rel=stable` / `rel=beta` / `rel=canary`

![그림 3.7](./images/fig03_07.png)
*📖 Kubernetes in Action 그림 3.7 (p.69) — app 라벨(어떤 앱)과 rel 라벨(어떤 릴리스)로 정리한 Pod들*

```yaml
# Chapter03/kubia-manual-with-labels.yaml (일부)
metadata:
  name: kubia-manual-v2
  labels:
    creation_method: manual
    env: prod
```
```bash
kubectl get po --show-labels
kubectl get po -L creation_method,env          # 특정 라벨을 컬럼으로
kubectl label po kubia-manual creation_method=manual
kubectl label po kubia-manual-v2 env=debug --overwrite   # 기존 값 변경
```

### 3.3 라벨 셀렉터 (Label Selector)
라벨로 리소스를 **골라내는** 조건입니다. **쿠버네티스 전체에서 가장 중요한 연결 고리**입니다 (Service·ReplicaSet·Deployment가 모두 셀렉터로 Pod를 찾음).

```bash
kubectl get po -l creation_method=manual   # 같다
kubectl get po -l env                      # env 라벨이 있는 것
kubectl get po -l '!env'                   # env 라벨이 없는 것
kubectl get po -l 'env in (prod,devel)'    # 집합
kubectl get po -l app=pc,rel=beta          # AND 조건
```

![그림 3.8](./images/fig03_08.png)
*📖 Kubernetes in Action 그림 3.8 (p.72) — app=pc 셀렉터로 상품 카탈로그 마이크로서비스의 Pod만 선택*

![그림 3.9](./images/fig03_09.png)
*📖 Kubernetes in Action 그림 3.9 (p.73) — app=pc,rel=beta 처럼 여러 셀렉터를 함께 쓰면 모두 만족하는 Pod만 선택*

### 3.4 라벨로 Pod 배치 노드 제한하기
노드에도 라벨을 붙이고, Pod에서 `nodeSelector`로 고를 수 있습니다.
```bash
kubectl label node <노드이름> gpu=true
```
```yaml
# Chapter03/kubia-gpu.yaml
spec:
  nodeSelector:
    gpu: "true"
  containers: ...
```
> 특정 노드 하나를 이름으로 지정하는 대신 **노드의 특성(라벨)** 으로 고르는 것이 쿠버네티스 방식입니다. 더 정교한 방법은 Day 13 (Node Affinity).

---

## 4. 어노테이션 (3.6절)
- 라벨처럼 key=value지만 **셀렉터로 선택할 수 없습니다.**
- 더 긴 정보를 담는 용도: 만든 사람, 설명, 도구가 쓰는 설정 등.
```bash
kubectl annotate pod kubia-manual mycompany.com/someannotation="foo bar"
kubectl describe pod kubia-manual
```

| | 라벨 | 어노테이션 |
|---|---|---|
| 용도 | 분류·선택 | 부가 정보 |
| 셀렉터 사용 | O | X |
| 크기 | 짧게 | 길어도 됨 (최대 256KB) |

---

## 5. 네임스페이스 (3.7절)
- 리소스를 **겹치지 않는 그룹**으로 나눕니다. 같은 이름도 네임스페이스가 다르면 사용 가능.
- 용도: 팀별·환경별(dev/qa/prod) 분리, 권한(Day 11)·자원 할당량(Day 12) 적용 단위.

```bash
kubectl get ns
kubectl get po -n kube-system
kubectl create namespace custom-namespace        # 또는 Chapter03/custom-namespace.yaml
kubectl create -f kubia-manual.yaml -n custom-namespace
kubectl config set-context --current --namespace=custom-namespace   # 기본 네임스페이스 변경
```

> ⚠️ 주의: 네임스페이스는 **이름만 나눌 뿐 네트워크를 격리하지 않습니다.** 다른 네임스페이스의 Pod도 IP를 알면 통신할 수 있습니다. 네트워크 격리는 NetworkPolicy (Day 11).

---

## 6. Pod 삭제 (3.8절)
```bash
kubectl delete po kubia-gpu
kubectl delete po -l creation_method=manual      # 라벨로 여러 개 삭제
kubectl delete ns custom-namespace               # 네임스페이스째 삭제 (안의 것도 모두)
kubectl delete po --all
kubectl delete all --all                         # 현재 네임스페이스의 (거의) 모든 리소스
```

![그림 3.10](./images/fig03_10.png)
*📖 Kubernetes in Action 그림 3.10 (p.81) — rel=canary 셀렉터로 카나리 Pod만 골라서 삭제*

> 삭제 시 쿠버네티스는 컨테이너에 **SIGTERM**을 보내고 기본 30초 기다린 뒤 **SIGKILL**합니다. 앱이 SIGTERM을 받으면 깔끔하게 종료하도록 만들어야 합니다 (Day 13).

---

## 7. 실습 (30분)

```bash
cd ../Chapter03          # education 폴더에서 시작

# 1) YAML로 Pod 만들기
kubectl create -f kubia-manual.yaml
kubectl get po kubia-manual -o wide
kubectl get po kubia-manual -o yaml | less       # status 영역 살펴보기
kubectl logs kubia-manual
kubectl port-forward kubia-manual 8888:8080 &
curl localhost:8888

# 2) 라벨
kubectl create -f kubia-manual-with-labels.yaml
kubectl get po --show-labels
kubectl label po kubia-manual creation_method=manual
kubectl label po kubia-manual-v2 env=debug --overwrite
kubectl get po -L creation_method,env
kubectl get po -l '!env'

# 3) 노드 라벨 + nodeSelector
kubectl get nodes
kubectl label node <워커노드 하나> gpu=true
kubectl create -f kubia-gpu.yaml
kubectl get po kubia-gpu -o wide                  # gpu=true 노드에 배치됐는지 확인

# 4) 네임스페이스
kubectl create -f custom-namespace.yaml
kubectl create -f kubia-manual.yaml -n custom-namespace   # 같은 이름이지만 생성됨
kubectl get po --all-namespaces | grep kubia-manual

# 5) 도전 과제: 컨테이너 2개짜리 Pod를 만들고 localhost로 통신 확인
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: two-containers
spec:
  containers:
  - name: web
    image: nginx
  - name: client
    image: busybox
    command: ["sh", "-c", "sleep 3600"]
EOF
kubectl exec two-containers -c client -- wget -qO- localhost:80 | head -5

# 정리
kubectl delete ns custom-namespace
kubectl delete po --all
```

---

## 정리
- Pod = 같은 노드에서 함께 실행되는 컨테이너 묶음. 네트워크(IP)를 공유한다.
- 컨테이너 하나엔 프로세스 하나, Pod 하나엔 꼭 필요한 컨테이너만.
- YAML은 `apiVersion / kind / metadata / spec` 구조. 모르면 `kubectl explain`.
- **라벨 + 셀렉터**가 쿠버네티스 리소스를 서로 연결하는 핵심 장치.
- 어노테이션은 선택 불가한 부가 정보, 네임스페이스는 이름·권한·할당량 분리 단위 (네트워크 격리 아님).

## 퀴즈
1. 같은 Pod의 두 컨테이너가 같은 포트(8080)를 쓰면?
2. 웹 서버와 DB를 한 Pod에 넣지 않는 이유 두 가지는?
3. `kubectl get po -l 'env in (prod,devel)'` 의 의미는?
4. 라벨과 어노테이션의 가장 큰 차이는?
5. 네임스페이스가 다르면 Pod끼리 통신할 수 없나?
6. 쿠버네티스가 컨테이너가 아니라 Pod를 기본 단위로 쓰는 이유를 두 가지 이상 말해 보라.

<details><summary>정답</summary>

1. 충돌한다. 같은 네트워크 네임스페이스(IP·포트 공간)를 공유하기 때문.
2. 서로 다른 노드에 배치해 자원을 효율적으로 쓸 수 없고, 서로 다른 비율로 확장할 수 없다.
3. env 라벨 값이 prod 또는 devel인 Pod.
4. 라벨은 셀렉터로 선택할 수 있고, 어노테이션은 선택할 수 없다.
5. 아니다. 네임스페이스는 네트워크를 격리하지 않는다 (NetworkPolicy가 필요).
6. (예) 컨테이너는 프로세스 하나만 담는 게 원칙이라 협력하는 프로세스를 묶을 단위가 필요하다 / Pod 안 컨테이너는 네트워크·볼륨을 공유하고 같은 노드에 함께 배치된다 / IP·스케일링·생명주기의 단위가 Pod다 / 특정 컨테이너 런타임에 묶이지 않는다.
</details>

## 다음 시간 예고
Pod를 직접 만들면 죽었을 때 아무도 살려 주지 않습니다. Pod를 **자동으로 유지·복구**해 주는 컨트롤러들을 배웁니다.
