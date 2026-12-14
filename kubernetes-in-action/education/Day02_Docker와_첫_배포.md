# Day 2. Docker 이미지 만들기와 쿠버네티스 첫 배포

> 책 범위: 2장 First steps with Docker and Kubernetes
> 실습 코드: `../Chapter02/kubia/` (이 `education` 폴더 기준 경로)

## 학습 목표
1. Dockerfile로 이미지를 만들고 컨테이너로 실행할 수 있다.
2. 이미지 레이어 구조를 이해한다.
3. kubectl로 앱을 배포하고, Service로 외부에 노출하고, 복제본 수를 늘릴 수 있다.
4. 컨테이너 · Pod · 노드의 관계를 설명할 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 1 복습 |
| 0:05–0:30 | Docker: 컨테이너 실행, 이미지 빌드, 레이어, 레지스트리 |
| 0:30–0:50 | 쿠버네티스 첫 배포: Pod, 컨트롤러, Service, 스케일 아웃 |
| 0:50–0:55 | 휴식 |
| 0:55–1:25 | 실습: kubia 앱 빌드 → 배포 → 노출 → 스케일 |
| 1:25–1:30 | 정리 & 퀴즈 |

---

## 1. Docker로 컨테이너 실행하기 (2.1절)

### 1.1 Hello World
```bash
docker run busybox echo "Hello world"
```

![그림 2.1](./images/fig02_01.png)
*📖 Kubernetes in Action 그림 2.1 (p.27) — busybox 이미지가 로컬에 없으면 Docker Hub에서 받아 와서 컨테이너를 만들고 echo 실행*

`docker run`이 하는 일:
1. 로컬에 이미지가 있는지 확인 → 없으면 레지스트리(Docker Hub)에서 **pull**.
2. 이미지로 컨테이너를 만들고, 명령(`echo "Hello world"`)을 실행.
3. 명령이 끝나면 컨테이너도 종료.

> 이미지 이름 뒤의 **태그**(`busybox:1.36`)로 버전을 지정합니다. 생략하면 `latest`.

### 1.2 예제 앱: kubia
책 전체에서 쓰는 아주 단순한 Node.js 웹 서버입니다. 요청을 받으면 **자기 호스트 이름**을 돌려줍니다 → 여러 복제본 중 어느 것이 응답했는지 알 수 있습니다.

```javascript
// Chapter02/kubia/app.js
const http = require('http');
const os = require('os');
console.log("Kubia server starting...");
var handler = function(request, response) {
  console.log("Received request from " + request.connection.remoteAddress);
  response.writeHead(200);
  response.end("You've hit " + os.hostname() + "\n");
};
var www = http.createServer(handler);
www.listen(8080);
```

### 1.3 Dockerfile과 이미지 빌드
```dockerfile
# Chapter02/kubia/Dockerfile
FROM node:7          # 기반(base) 이미지
ADD app.js /app.js   # 앱 파일을 이미지에 추가
ENTRYPOINT ["node", "app.js"]   # 컨테이너 시작 시 실행할 명령
```

```bash
docker build -t kubia .
```

![그림 2.2](./images/fig02_02.png)
*📖 Kubernetes in Action 그림 2.2 (p.30) — docker build: 디렉터리 내용(Dockerfile, app.js)을 Docker 데몬에 보내 새 이미지를 만든다*

> 빌드는 **Docker 데몬**이 합니다. 그래서 디렉터리 전체가 데몬으로 전송됩니다 → 불필요한 큰 파일을 빌드 디렉터리에 두지 마세요.

### 1.4 이미지 레이어
- Dockerfile의 명령 하나하나가 **레이어** 하나가 됩니다.
- 같은 기반 이미지를 쓰는 이미지들은 그 레이어를 **공유** → 한 번만 다운로드·저장.

![그림 2.3](./images/fig02_03.png)
*📖 Kubernetes in Action 그림 2.3 (p.31) — 이미지는 레이어로 구성되고, 여러 이미지가 같은 레이어를 공유할 수 있다*

### 1.5 컨테이너 실행과 확인
```bash
docker run --name kubia-container -p 8080:8080 -d kubia
curl localhost:8080                  # You've hit 44d76963e8e1  ← 컨테이너 ID = 호스트 이름
docker ps                            # 실행 중인 컨테이너
docker inspect kubia-container       # 상세 정보 (JSON)
docker exec -it kubia-container bash # 컨테이너 안으로 들어가기
  ps aux                             # 컨테이너 안에서는 node 프로세스만 보임 (PID 네임스페이스)
docker stop kubia-container && docker rm kubia-container
```

### 1.6 레지스트리에 푸시
```bash
docker tag kubia <내 Docker Hub ID>/kubia
docker push <내 Docker Hub ID>/kubia
```
> 다른 서버(쿠버네티스 노드)가 이미지를 쓰려면 **레지스트리에 올라가 있어야** 합니다.
> kind를 쓰면 푸시 대신 `kind load docker-image kubia --name kia` 로 노드에 직접 넣을 수 있습니다.

---

## 2. 쿠버네티스 클러스터와 kubectl (2.2절)

![그림 2.4](./images/fig02_04.png)
*📖 Kubernetes in Action 그림 2.4 (p.40) — 내 PC의 kubectl이 클러스터의 마스터(API 서버)에 REST 요청을 보내고, 마스터가 워커 노드를 제어한다*

- 책은 **Minikube**(단일 노드 로컬 클러스터)와 **GKE**(구글 클라우드 관리형)를 사용합니다.
- 우리는 Day 1에서 만든 3노드 클러스터를 씁니다.

```bash
kubectl get nodes
kubectl describe node <이름>
```

---

## 3. 쿠버네티스에 첫 앱 배포 (2.3절)

### 3.1 배포 명령
```bash
# 책(구버전)
kubectl run kubia --image=luksa/kubia --port=8080 --generator=run/v1

# ⚠️ 최신 버전
kubectl create deployment kubia --image=luksa/kubia --port=8080
```

### 3.2 Pod란?
- 쿠버네티스는 컨테이너를 **직접 다루지 않고 Pod 단위로** 다룹니다.
- **Pod = 함께 실행되는 하나 이상의 컨테이너 묶음.** 같은 Pod의 컨테이너는 항상 **같은 노드**에서 실행되고, IP와 호스트 이름을 공유합니다. (Day 3에서 자세히)

![그림 2.5](./images/fig02_05.png)
*📖 Kubernetes in Action 그림 2.5 (p.43) — 컨테이너, Pod, 워커 노드의 관계: 노드 안에 여러 Pod, Pod 안에 하나 이상의 컨테이너, Pod마다 고유 IP*

```bash
kubectl get pods
kubectl get pods -o wide     # 어느 노드에 배치됐는지, Pod IP
kubectl describe pod <이름>  # 이벤트(스케줄링, 이미지 pull, 시작) 확인
```

### 3.3 명령 하나 뒤에서 일어난 일

![그림 2.6](./images/fig02_06.png)
*📖 Kubernetes in Action 그림 2.6 (p.45) — kubectl → API 서버 → 스케줄러가 노드 선택 → Kubelet이 Docker에 이미지 pull·실행 지시*

1. kubectl이 API 서버에 REST 요청 → 컨트롤러 객체(책: ReplicationController, 최신: Deployment) 생성.
2. 컨트롤러가 Pod를 만든다.
3. 스케줄러가 Pod를 워커 노드에 배치.
4. 해당 노드의 Kubelet이 이미지를 받아 컨테이너 실행.

### 3.4 외부에서 접속하기: Service
Pod IP는 **클러스터 내부용**이고, Pod는 언제든 죽고 새로 생기며 IP가 바뀝니다. 그래서 **Service**라는 고정된 접점을 만듭니다.

```bash
# 책: kubectl expose rc kubia --type=LoadBalancer --name kubia-http
kubectl expose deployment kubia --type=LoadBalancer --name kubia-http --port=8080
kubectl get services
```
- 클라우드라면 `EXTERNAL-IP`에 공인 IP가 생깁니다.
- Minikube: `minikube service kubia-http` / kind: `kubectl port-forward svc/kubia-http 8080:8080`

### 3.5 전체 그림

![그림 2.7](./images/fig02_07.png)
*📖 Kubernetes in Action 그림 2.7 (p.47) — 우리 시스템은 컨트롤러(ReplicationController), Pod, Service로 이루어져 있다*

| 객체 | 역할 |
|---|---|
| **Pod** | 실제 컨테이너가 실행되는 단위. 수명이 짧고 IP가 바뀜 |
| **컨트롤러** (RC/ReplicaSet/Deployment) | 원하는 개수만큼 Pod가 **항상** 실행되도록 유지 |
| **Service** | 여러 Pod 앞의 **고정 IP·포트**. 요청을 Pod들에 나눠 줌 |

### 3.6 수평 확장 (Scale out)
```bash
# 책: kubectl scale rc kubia --replicas=3
kubectl scale deployment kubia --replicas=3
kubectl get pods -o wide
curl <서비스 주소>:8080   # 여러 번 호출 → 응답하는 호스트 이름이 바뀜!
```

![그림 2.8](./images/fig02_08.png)
*📖 Kubernetes in Action 그림 2.8 (p.51) — 같은 컨트롤러가 관리하는 Pod 3개가 하나의 Service IP로 노출된다*

> 핵심 메시지: 우리는 "3개를 실행하라"고 **원하는 상태만 선언**했습니다. 어떻게 만들지, 어디에 놓을지는 쿠버네티스가 정합니다.

### 3.7 대시보드
![그림 2.9](./images/fig02_09.png)
*📖 Kubernetes in Action 그림 2.9 (p.53) — 쿠버네티스 웹 대시보드 화면*

> 실무에서는 대시보드보다 **kubectl, k9s, Lens** 같은 도구를 많이 씁니다. 대시보드는 보안상 기본 설치되지 않는 경우가 많습니다.

---

## 4. 실습 (30분)

```bash
cd ../Chapter02/kubia          # education 폴더에서 시작

# 1) 이미지 빌드 & 로컬 실행
docker build -t kubia .
docker run -d --name kubia-container -p 8080:8080 kubia
curl localhost:8080
docker logs kubia-container
docker rm -f kubia-container

# 2) 클러스터에서 이미지 쓰기 (둘 중 하나)
kind load docker-image kubia --name kia         # kind
# 또는 docker push <ID>/kubia  후 이미지 이름에 <ID>/kubia 사용
# 바로 해 보려면 책 저자의 공개 이미지 luksa/kubia 사용

# 3) 배포
kubectl create deployment kubia --image=luksa/kubia --port=8080
kubectl get deploy,rs,pods -o wide

# 4) 노출
kubectl expose deployment kubia --type=NodePort --name kubia-http --port=8080
kubectl get svc kubia-http
kubectl port-forward svc/kubia-http 8080:8080 &
curl localhost:8080

# 5) 스케일
kubectl scale deployment kubia --replicas=3
kubectl get pods -o wide                       # 노드에 흩어졌는지 확인

# 클러스터 안에서 여러 번 호출 → 응답 호스트가 바뀜 (port-forward는 한 Pod로만 감)
kubectl run tmp --rm -it --image=busybox --restart=Never -- \
  sh -c 'for i in 1 2 3 4 5 6; do wget -qO- kubia-http:8080; done'

# 6) Pod 하나 지워 보기 → 바로 새 Pod가 생김
kubectl delete pod <pod 이름>
kubectl get pods -w

# 정리
kubectl delete svc kubia-http && kubectl delete deployment kubia
```

---

## 정리
- `docker build` → 이미지, `docker run` → 컨테이너, `docker push` → 레지스트리.
- 이미지는 레이어로 구성되고 레이어는 공유된다.
- 쿠버네티스의 최소 배포 단위는 **Pod**.
- 컨트롤러가 Pod 개수를 유지하고, Service가 고정 접점을 제공한다.
- `kubectl scale`로 선언만 바꾸면 쿠버네티스가 알아서 맞춘다.

## 퀴즈
1. `docker run`을 했는데 로컬에 이미지가 없으면 어떻게 되나?
2. 쿠버네티스가 컨테이너를 직접 다루지 않고 사용하는 단위는?
3. Pod의 IP로 직접 접속하지 않고 Service를 쓰는 이유는?
4. Pod를 직접 지웠는데 다시 생겼다. 누가 만들었나?
5. 노드가 이미지를 받으려면 이미지가 어디에 있어야 하나?

<details><summary>정답</summary>

1. 레지스트리(기본 Docker Hub)에서 자동으로 pull한 뒤 실행한다.
2. Pod.
3. Pod는 수시로 죽고 새로 생겨 IP가 바뀌며, 여러 개일 때 부하를 나눠야 하기 때문.
4. 컨트롤러(ReplicaSet/ReplicationController). 원하는 개수를 유지한다.
5. 노드가 접근할 수 있는 레지스트리 (또는 노드에 직접 로드된 이미지).
</details>

## 다음 시간 예고
Pod를 명령어가 아니라 **YAML로** 직접 만들고, 라벨·네임스페이스로 정리하는 법을 배웁니다.

---

## 부록. Dockerfile 모범 사례 요약 (Docker 공식 문서 기준)

> 출처: Docker 공식 문서 **"Building best practices"** — https://docs.docker.com/build/building/best-practices/
> 책 범위 밖의 보충 자료입니다. 책의 kubia Dockerfile은 개념 설명용이라 아주 단순하므로, 실무에서는 아래 권장 사항을 따르세요.

### A.1 일반 권장 사항 (General best practices)

| # | 권장 사항 | 요점 |
|---|---|---|
| 1 | **멀티 스테이지 빌드 사용** | 빌드 단계와 실행 단계를 나눠, 최종 이미지에는 실행에 필요한 것만 남긴다. 스테이지는 병렬로 빌드될 수 있다. 공통 부분은 **재사용 스테이지**로 만들어 한 번만 빌드한다. |
| 2 | **알맞은 베이스 이미지 선택** | 신뢰할 수 있는 출처(**Docker Official Images**, Verified Publisher, Docker-Sponsored Open Source)의 이미지를 쓴다. 요구 사항을 만족하는 **최소 이미지**를 고른다. 빌드·테스트용과 운영용 이미지를 따로 두는 것도 고려한다. |
| 3 | **이미지를 자주 다시 빌드** | 이미지는 빌드 시점의 스냅샷이다. 보안 업데이트를 반영하려면 주기적으로 다시 빌드한다. `--pull`은 새 베이스 이미지를 받아 오고, `--no-cache`는 모든 레이어를 다시 실행한다. |
| 4 | **`.dockerignore`로 제외** | 빌드와 관계없는 파일을 빌드 컨텍스트에서 뺀다. `.gitignore`와 같은 패턴 문법을 쓴다. |
| 5 | **일회용(ephemeral) 컨테이너** | 컨테이너는 최소한의 설정만으로 멈추고, 지우고, 새로 만들 수 있어야 한다. (12-Factor App의 "Processes") |
| 6 | **불필요한 패키지 설치 금지** | "있으면 좋을 것 같은" 패키지는 넣지 않는다. 예: DB 이미지에 텍스트 편집기. 복잡도, 의존성, 크기, 빌드 시간이 모두 줄어든다. |
| 7 | **애플리케이션 분리** | 컨테이너 하나는 **관심사 하나**만 맡는다. 웹 앱, DB, 캐시는 각각 다른 컨테이너로 나눈다. "컨테이너당 프로세스 하나"는 엄격한 규칙이 아니라 **경험칙**이다. |
| 8 | **여러 줄 인자 정렬** | 패키지 목록 같은 여러 줄 인자를 알파벳순으로 정렬하면 중복을 막고 리뷰하기 쉽다. |
| 9 | **빌드 캐시 활용** | Docker는 명령을 위에서부터 차례로 실행하며 캐시를 재사용한다. 어떤 변경이 캐시를 무효화하는지 이해해야 빌드가 빨라진다. |
| 10 | **베이스 이미지 버전 고정** | 태그는 바뀔 수 있다(`alpine:3.21`도 다른 패치 버전을 가리킬 수 있음). 완전히 고정하려면 **digest**로 지정한다. 대신 보안 패치를 직접 반영해야 하므로 Docker Scout나 Dependabot으로 업데이트를 관리한다. |
| 11 | **CI에서 빌드·테스트** | 소스가 바뀌거나 PR이 올라오면 GitHub Actions 같은 CI 파이프라인이 자동으로 이미지를 빌드·태그·테스트하게 한다. |

```bash
# 3. 새 베이스 이미지를 받고, 모든 단계를 처음부터 다시 실행
docker build --pull --no-cache -t my-image:my-tag .
```

```dockerfile
# 10. digest로 베이스 이미지 고정
FROM alpine:3.21@sha256:a8560b36e8b8210634f77d9f7f9efd7ffa463e380b75e2e74aff4511df3ef88c
```

### A.2 Dockerfile 명령별 권장 사항 (Dockerfile instructions)

| 명령 | 권장 사항 |
|---|---|
| **FROM** | 가능하면 최신 **공식 이미지**를 쓴다. 공식 문서는 작고(6MB 미만) 잘 관리되는 **Alpine**을 권장한다. |
| **LABEL** | 프로젝트, 버전, 라이선스 같은 메타데이터를 기록한다. 공백이 있는 값은 따옴표로 감싼다. |
| **RUN** | 길면 `\`로 줄을 나누고 `&&`로 잇는다. heredoc(`RUN <<EOF`)도 쓸 수 있다. |
| RUN: apt-get | `apt-get update`와 `apt-get install`은 **반드시 같은 RUN**에서 실행한다. 따로 쓰면 캐시 때문에 오래된 패키지 목록이 쓰인다. 마지막에 `rm -rf /var/lib/apt/lists/*`로 크기를 줄인다. |
| RUN: 파이프 | `sh -c`는 파이프의 **마지막 명령의 종료 코드만** 본다. 앞 명령의 실패도 잡으려면 `set -o pipefail &&`를 붙인다. dash처럼 pipefail을 지원하지 않는 셸에서는 `RUN ["/bin/bash", "-c", "set -o pipefail && ..."]` 형식을 쓴다. |
| **CMD** | 거의 항상 **exec 형식** `CMD ["실행파일", "인자"]`를 쓴다. 서비스 이미지 예: `CMD ["apache2", "-DFOREGROUND"]`. |
| **EXPOSE** | 애플리케이션이 전통적으로 쓰는 포트를 적는다(Apache 80, MongoDB 27017). |
| **ENV** | `PATH`를 확장하거나 버전 번호를 지정할 때 쓴다. ⚠️ ENV 한 줄이 레이어 하나가 되며, 나중에 `unset`해도 **값이 레이어에 남는다**. 잠깐만 필요한 값은 하나의 RUN 안에서 설정하고, 쓰고, 해제한다. |
| **ADD / COPY** | 파일 복사에는 **COPY**를 쓴다. 스테이지 간 복사도 COPY를 쓴다. 원격 파일 다운로드는 **ADD**(`--checksum`으로 검증)를 쓴다. RUN 안에서 잠깐만 필요한 파일은 `RUN --mount=type=bind`로 마운트한다. |
| **ENTRYPOINT** | 이미지의 주 명령은 ENTRYPOINT, 기본 인자는 CMD에 둔다(`ENTRYPOINT ["s3cmd"]` + `CMD ["--help"]`). 헬퍼 스크립트를 쓸 때는 마지막에 `exec "$@"`를 써서 앱이 **PID 1**이 되어 신호를 받게 한다. |
| **VOLUME** | DB 저장소, 설정, 컨테이너가 만드는 파일처럼 **바뀌는 데이터**의 위치를 VOLUME으로 노출한다. |
| **USER** | 권한이 필요 없는 서비스는 사용자·그룹을 만들어 **non-root로 실행**한다. 이때 UID/GID를 명시하는 것도 고려한다. `sudo`는 피하고, root로 초기화한 뒤 일반 사용자로 실행해야 하면 `gosu`를 쓴다. USER를 자주 바꾸지 않는다. |
| **WORKDIR** | 항상 **절대 경로**를 쓴다. `RUN cd ... && ...` 대신 WORKDIR을 쓴다. |
| **ONBUILD** | 이 이미지를 FROM으로 쓰는 자식 이미지의 빌드 때 실행된다. 언어 스택 이미지용이며, 별도 태그(예: `-onbuild`)를 붙인다. |

```dockerfile
# apt-get: update + install을 한 RUN에서, 패키지는 정렬, 목록 캐시 삭제
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

# USER: 전용 사용자로 실행
RUN groupadd -r app && useradd --no-log-init -r -g app app
USER app
```

### A.3 쿠버네티스 관점에서 덧붙일 점 (강의 보충)
공식 문서 내용 중 이 과정에서 다시 나오는 것들입니다.
- **일회용 컨테이너(5)**: Pod는 언제든 지워지고 다른 노드에서 다시 만들어집니다 (Day 4).
- **애플리케이션 분리(7)**: Pod 안의 컨테이너 구성과 같은 원리입니다 (Day 3).
- **exec 형식과 PID 1(ENTRYPOINT)**: 앱이 SIGTERM을 받아야 Pod가 정상 종료됩니다. 받지 못하면 유예 시간(기본 30초)이 지난 뒤 강제 종료됩니다 (Day 13).
- **non-root 실행(USER)**: Pod의 `securityContext.runAsNonRoot`와 이어집니다 (Day 11).
- **ENV 값이 레이어에 남음**: 비밀 값은 이미지에 넣지 말고 Secret으로 주입합니다 (Day 7).

### A.4 적용 예: kubia Dockerfile 개선 전/후

```dockerfile
# 책 원본 (Chapter02/kubia/Dockerfile)
FROM node:7
ADD app.js /app.js
ENTRYPOINT ["node", "app.js"]
```

```dockerfile
# 개선 버전 (Chapter02/kubia/Dockerfile.best 로 저장)
# FROM: 공식 이미지 + Alpine, 태그 고정 (운영에서는 digest 고정도 고려)
FROM node:22-alpine
# WORKDIR: 절대 경로
WORKDIR /app
# ADD/COPY: 단순 복사는 COPY. --chown으로 실행 사용자(node)가 읽을 수 있게 함
COPY --chown=node:node app.js .
# USER: 베이스 이미지에 있는 일반 사용자(node)로 실행
USER node
# EXPOSE: 앱이 쓰는 포트
EXPOSE 8080
# ENTRYPOINT: exec 형식
ENTRYPOINT ["node", "app.js"]
```

| 원본의 문제 | 공식 권장 사항 |
|---|---|
| `node:7`: 오래되고 큰 이미지 | 2·10번, FROM: 최신 공식 이미지, 최소 이미지, 버전 고정 |
| `ADD app.js` | ADD/COPY: 단순 복사는 COPY |
| 루트 디렉터리(`/`)에 복사 | WORKDIR: 절대 경로의 작업 디렉터리 사용 |
| root로 실행 | USER: non-root로 실행 |

```bash
# 크기 비교 (Chapter02/kubia 폴더에서)
cd ../Chapter02/kubia
docker build -t kubia:book .
docker build --pull -t kubia:best -f Dockerfile.best .
docker images | grep kubia
```

> ⚠️ Dockerfile은 **줄 끝 주석을 지원하지 않습니다**. `FROM node:22-alpine  # 설명`처럼 쓰면 `#` 뒤도 인자로 처리되어 빌드가 실패합니다. 주석은 반드시 별도 줄에 쓰세요.
>
> 참고: kubia의 `app.js`에는 SIGTERM 처리 코드가 없습니다. 그래서 Pod를 지울 때 종료가 늦어질 수 있습니다. 실제 앱에서는 `process.on('SIGTERM', ...)`으로 신호를 처리하세요.

### A.5 체크리스트 (빌드 전 확인)
- [ ] 신뢰할 수 있는 **최소 베이스 이미지**이고 버전이 고정되어 있나?
- [ ] **멀티 스테이지**로 빌드 도구를 최종 이미지에서 뺐나?
- [ ] `.dockerignore`가 있나?
- [ ] 불필요한 패키지가 없나? `apt-get update`와 `install`이 같은 RUN에 있나?
- [ ] 자주 바뀌는 단계가 아래쪽에 있어 **캐시**를 잘 활용하나?
- [ ] 비밀 값이 `ENV`나 레이어에 남지 않나?
- [ ] **non-root USER**로 실행하나?
- [ ] `CMD`/`ENTRYPOINT`가 **exec 형식**인가?
- [ ] 정기적으로 `--pull` 해서 **다시 빌드**하고 있나? (CI)
