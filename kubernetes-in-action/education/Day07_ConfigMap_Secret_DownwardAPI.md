# Day 7. 설정 분리하기: ConfigMap, Secret, Downward API

> 책 범위: 7장 ConfigMaps and Secrets / 8장 Accessing pod metadata and other resources from applications
> 실습 코드: `../Chapter07/`, `../Chapter08/` (이 `education` 폴더 기준 경로)

## 학습 목표
1. 컨테이너에 설정을 전달하는 세 가지 방법(명령 인자, 환경변수, 파일)을 안다.
2. ConfigMap을 만들어 환경변수·명령 인자·볼륨 파일로 전달할 수 있다.
3. Secret이 ConfigMap과 어떻게 다른지 설명할 수 있다.
4. Downward API로 Pod 자신의 정보를 앱에 전달할 수 있다.
5. Pod 안에서 API 서버와 통신하는 방법을 이해한다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 6 복습 |
| 0:05–0:15 | 설정 전달 방법: command/args, env |
| 0:15–0:35 | ConfigMap |
| 0:35–0:45 | Secret |
| 0:45–0:50 | Downward API, Pod에서 API 서버 호출 (개요) |
| 0:50–0:55 | 휴식 |
| 0:55–1:25 | 실습: fortune 앱 설정 분리 |
| 1:25–1:30 | 정리 & 퀴즈 |

---

## 1. 왜 설정을 분리하나 (7.1절)
- 같은 이미지를 **개발·테스트·운영**에서 다른 설정으로 쓰고 싶다.
- 설정을 이미지에 넣으면 바꿀 때마다 다시 빌드해야 하고, 비밀번호가 이미지에 노출된다.

**설정 전달 방법**
1. 명령줄 인자 (command / args)
2. 환경변수 (env)
3. 설정 파일 (볼륨으로 마운트)

## 2. 명령 인자 전달 (7.2절)

| Docker (Dockerfile) | 쿠버네티스 (Pod spec) | 의미 |
|---|---|---|
| `ENTRYPOINT` | `command` | 실행할 프로그램 |
| `CMD` | `args` | 프로그램에 넘길 인자 |

```yaml
# Chapter07/fortune-pod-args.yaml (일부)
- image: luksa/fortune:args
  args: ["2"]          # 2초마다 명언 생성
```
> Dockerfile은 **exec 형식** `ENTRYPOINT ["node", "app.js"]` 을 쓰세요. shell 형식(`ENTRYPOINT node app.js`)은 셸이 PID 1이 되어 SIGTERM이 앱에 전달되지 않습니다.

## 3. 환경변수 (7.3절)
환경변수는 **컨테이너 단위**로 설정합니다 (Pod 전체 단위 아님).

![그림 7.1](./images/fig07_01.png)
*📖 Kubernetes in Action 그림 7.1 (p.196) — 환경변수는 컨테이너마다 따로 설정할 수 있다*

```yaml
env:
- name: INTERVAL
  value: "30"
- name: SECOND_VAR
  value: "$(INTERVAL)bar"    # 다른 변수 참조 가능
```
> 단점: 값이 Pod 정의에 **하드코딩**됨 → 환경마다 Pod YAML이 달라져야 함. 그래서 ConfigMap.

---

## 4. ConfigMap (7.4절)

### 4.1 개념
- 설정을 **key-value 쌍**으로 담는 별도 리소스.
- 앱은 ConfigMap을 **직접 읽지 않습니다.** 쿠버네티스가 그 값을 **환경변수나 볼륨 파일로** 컨테이너에 넣어 줍니다 → 앱은 쿠버네티스를 몰라도 됨.

![그림 7.2](./images/fig07_02.png)
*📖 Kubernetes in Action 그림 7.2 (p.199) — Pod는 ConfigMap을 환경변수와 볼륨(파일)으로 사용한다*

- 환경별로 **같은 이름의 ConfigMap**을 다른 내용으로 만들면, Pod YAML은 그대로 재사용.

![그림 7.3](./images/fig07_03.png)
*📖 Kubernetes in Action 그림 7.3 (p.199) — 개발 네임스페이스와 운영 네임스페이스에 같은 이름, 다른 내용의 ConfigMap*

### 4.2 ConfigMap 만들기
```bash
kubectl create configmap fortune-config --from-literal=sleep-interval=25
```

![그림 7.4](./images/fig07_04.png)
*📖 Kubernetes in Action 그림 7.4 (p.200) — sleep-interval=25 항목 하나를 가진 ConfigMap*

```bash
# 파일, 디렉터리, 리터럴을 섞어서
kubectl create configmap my-config \
  --from-file=foo.json \               # 파일 이름이 key
  --from-file=bar=foobar.conf \        # key를 직접 지정
  --from-file=config-opts/ \           # 디렉터리의 모든 파일
  --from-literal=some=thing
```

![그림 7.5](./images/fig07_05.png)
*📖 Kubernetes in Action 그림 7.5 (p.202) — 개별 파일, 디렉터리, 리터럴 값으로 ConfigMap 만들기*

### 4.3 환경변수로 전달
```yaml
# Chapter07/fortune-pod-env-configmap.yaml
env:
- name: INTERVAL
  valueFrom:
    configMapKeyRef:
      name: fortune-config
      key: sleep-interval
```

![그림 7.6](./images/fig07_06.png)
*📖 Kubernetes in Action 그림 7.6 (p.203) — ConfigMap의 sleep-interval 값을 html-generator 컨테이너의 INTERVAL 환경변수로 전달*

- ConfigMap이 없으면 → 컨테이너가 시작하지 못함 (`optional: true` 로 무시 가능).
- 모든 항목을 한꺼번에: `envFrom: - configMapRef: {name: my-config}` (prefix 지정 가능, 변수 이름으로 쓸 수 없는 key는 건너뜀)

### 4.4 명령 인자로 전달
환경변수로 먼저 받은 뒤 `$(변수)` 로 args에서 참조합니다.
```yaml
args: ["$(INTERVAL)"]
```

![그림 7.7](./images/fig07_07.png)
*📖 Kubernetes in Action 그림 7.7 (p.205) — ConfigMap 값을 환경변수로 받고, 그것을 명령 인자로 넘긴다*

### 4.5 볼륨(파일)로 전달 — 설정 파일 전체
nginx 설정 파일처럼 **큰 설정**은 파일로 넣는 것이 좋습니다.

![그림 7.8](./images/fig07_08.png)
*📖 Kubernetes in Action 그림 7.8 (p.206) — configmap-files 디렉터리: my-nginx-config.conf(gzip 설정)와 sleep-interval 파일*

```bash
kubectl create configmap fortune-config --from-file=configmap-files
```
```yaml
# Chapter07/fortune-pod-configmap-volume.yaml (일부)
containers:
- image: nginx:alpine
  name: web-server
  volumeMounts:
  - name: config
    mountPath: /etc/nginx/conf.d
    readOnly: true
volumes:
- name: config
  configMap:
    name: fortune-config
```

![그림 7.9](./images/fig07_09.png)
*📖 Kubernetes in Action 그림 7.9 (p.208) — ConfigMap의 각 항목이 볼륨 안의 파일이 되어 /etc/nginx/conf.d에 마운트된다*

- `items:` 로 **일부 항목만** 파일로 만들 수 있음.
- ⚠️ 디렉터리에 마운트하면 그 디렉터리의 **기존 파일은 가려집니다.** 파일 하나만 넣으려면 `subPath`:

![그림 7.10](./images/fig07_10.png)
*📖 Kubernetes in Action 그림 7.10 (p.210) — subPath로 볼륨의 파일 하나만 기존 디렉터리에 마운트 (다른 파일은 그대로)*

### 4.6 앱을 재시작하지 않고 설정 바꾸기
- **볼륨으로 마운트한 ConfigMap**은 ConfigMap을 수정하면 **파일이 자동 갱신**됩니다 (최대 1분 정도 지연). 앱이 파일 변경을 감지해 다시 읽어야 함 (nginx: `nginx -s reload`).
- ⚠️ **환경변수**는 갱신되지 않습니다 (컨테이너 재시작 필요). **subPath 마운트**도 갱신되지 않습니다.
- 주의: 이미 실행 중인 Pod와 새 Pod의 설정이 달라질 수 있음 → 운영에서는 ConfigMap을 바꿀 때 롤아웃(Day 8)으로 Pod를 교체하는 것이 안전.

---

## 5. Secret (7.5절)

### 5.1 ConfigMap과의 차이
| | ConfigMap | Secret |
|---|---|---|
| 용도 | 일반 설정 | 비밀번호, 토큰, 인증서 키 |
| 저장 | 평문 | **Base64 인코딩** (암호화 아님!) |
| 노드 전달 | | 그 Secret을 쓰는 Pod가 있는 노드에만 전달 |
| 볼륨 저장 | 디스크 | **메모리(tmpfs)** – 디스크에 남지 않음 |
| 크기 | | 최대 1MB |

> ⚠️ Base64는 **누구나 디코딩**할 수 있습니다. etcd 암호화(Encryption at rest)와 RBAC(Day 11)로 보호해야 합니다.

### 5.2 기본 토큰 Secret
책에서는 모든 Pod에 `default-token-xxxxx` Secret이 자동 마운트됩니다 (`/var/run/secrets/kubernetes.io/serviceaccount`).

![그림 7.11](./images/fig07_11.png)
*📖 Kubernetes in Action 그림 7.11 (p.216) — default-token Secret이 자동으로 만들어지고 모든 Pod에 볼륨으로 마운트된다*

> ⚠️ 최신 버전(1.24+): Secret을 자동 생성하지 않고, **만료 시간이 있는 토큰을 projected 볼륨으로** 마운트합니다. 마운트 경로와 파일(ca.crt, namespace, token)은 같습니다.

### 5.3 Secret 만들고 쓰기
```bash
cd Chapter07/fortune-https
kubectl create secret generic fortune-https --from-file=https.key --from-file=https.cert --from-file=foo
kubectl get secret fortune-https -o yaml        # data의 값이 Base64
```
```yaml
# 평문으로 쓰고 싶으면 stringData (저장 시 Base64로 변환)
stringData:
  password: s3cr3t
```

![그림 7.12](./images/fig07_12.png)
*📖 Kubernetes in Action 그림 7.12 (p.220) — ConfigMap(nginx 설정, 주기)과 Secret(인증서, 키)을 함께 사용하는 fortune-https Pod*

**Secret을 환경변수로 쓰는 것은 권장하지 않습니다** — 에러 로그나 자식 프로세스로 값이 새어 나가기 쉽습니다. 가능하면 **볼륨**으로.

### 5.4 프라이빗 레지스트리 인증
```bash
kubectl create secret docker-registry mydockerhubsecret \
  --docker-username=myuser --docker-password=mypw --docker-email=my@mail.com
```
```yaml
spec:
  imagePullSecrets:
  - name: mydockerhubsecret
```

---

## 6. Downward API: Pod 자신의 정보 얻기 (8.1절)
Pod 이름, IP, 노드 이름처럼 **실행되어야 알 수 있는 정보**를 앱에 전달합니다.

![그림 8.1](./images/fig08_01.png)
*📖 Kubernetes in Action 그림 8.1 (p.226) — Downward API는 Pod 메타데이터를 환경변수 또는 파일로 노출한다*

전달 가능한 정보: Pod 이름·IP·네임스페이스, 노드 이름, ServiceAccount 이름, CPU/메모리 requests·limits, **라벨·어노테이션(볼륨으로만)**.

```yaml
# Chapter08/downward-api-env.yaml (일부)
env:
- name: POD_NAME
  valueFrom:
    fieldRef:
      fieldPath: metadata.name
- name: NODE_NAME
  valueFrom:
    fieldRef:
      fieldPath: spec.nodeName
- name: CONTAINER_MEMORY_LIMIT_KIBIBYTES
  valueFrom:
    resourceFieldRef:
      resource: limits.memory
      divisor: 1Ki
```

![그림 8.2](./images/fig08_02.png)
*📖 Kubernetes in Action 그림 8.2 (p.229) — Pod 메타데이터와 속성을 환경변수로 노출*

![그림 8.3](./images/fig08_03.png)
*📖 Kubernetes in Action 그림 8.3 (p.231) — downwardAPI 볼륨으로 메타데이터를 파일로 전달 (라벨·어노테이션은 실행 중 변경되면 파일도 갱신)*

---

## 7. Pod 안에서 API 서버와 대화하기 (8.2절, 개요)
Downward API로 얻을 수 없는 정보(다른 Pod 목록 등)가 필요하면 **API 서버에 직접** 묻습니다.

![그림 8.4](./images/fig08_04.png)
*📖 Kubernetes in Action 그림 8.4 (p.234) — Pod 안의 앱이 API 서버에 다른 API 객체 정보를 요청한다*

필요한 것 세 가지 (모두 자동 마운트된 디렉터리에 있음):
1. **API 서버 주소**: `https://kubernetes` (default 네임스페이스의 kubernetes Service)
2. **서버 인증서 검증**: `ca.crt`
3. **내 신원 증명**: `token` → `Authorization: Bearer <token>` 헤더

![그림 8.5](./images/fig08_05.png)
*📖 Kubernetes in Action 그림 8.5 (p.243) — 자동 마운트된 파일(ca.crt, token, namespace)로 API 서버와 통신*

```bash
kubectl run curl --image=curlimages/curl --command -- sleep 9999999
kubectl exec -it curl -- sh
SA=/var/run/secrets/kubernetes.io/serviceaccount
TOKEN=$(cat $SA/token); NS=$(cat $SA/namespace)
curl --cacert $SA/ca.crt -H "Authorization: Bearer $TOKEN" https://kubernetes/api/v1/namespaces/$NS/pods
# RBAC 때문에 403 Forbidden이 나올 수 있다 → Day 11에서 권한 부여
```

**앰배서더 컨테이너 패턴**: `kubectl proxy` 를 실행하는 사이드카를 두면, 앱은 `http://localhost:8001` 로 인증·TLS 없이 요청할 수 있습니다.

![그림 8.6](./images/fig08_06.png)
*📖 Kubernetes in Action 그림 8.6 (p.244) — 앰배서더 컨테이너(kubectl proxy)를 통해 API 서버에 접속*

![그림 8.7](./images/fig08_07.png)
*📖 Kubernetes in Action 그림 8.7 (p.246) — 암호화, 인증, 서버 검증을 앰배서더 컨테이너에 맡긴다*

> 실무에서는 언어별 **클라이언트 라이브러리**(Go client-go, Python kubernetes, Java fabric8 등)를 씁니다. 이들은 Pod 안에서 자동으로 토큰과 인증서를 찾아 씁니다.

---

## 8. 실습 (30분)

```bash
cd ../Chapter07          # education 폴더에서 시작

# 1) ConfigMap → 환경변수
kubectl create configmap fortune-config --from-literal=sleep-interval=25
kubectl create -f fortune-pod-env-configmap.yaml
kubectl exec fortune-env-from-configmap -c html-generator -- env | grep INTERVAL

# 2) ConfigMap → 볼륨 (nginx gzip 설정)
kubectl delete configmap fortune-config
kubectl create configmap fortune-config --from-file=configmap-files
kubectl get configmap fortune-config -o yaml
kubectl create -f fortune-pod-configmap-volume.yaml
kubectl port-forward fortune-configmap-volume 8080:80 &
curl -H "Accept-Encoding: gzip" -I localhost:8080          # Content-Encoding: gzip
kubectl exec fortune-configmap-volume -c web-server -- ls /etc/nginx/conf.d

# 3) 재시작 없이 설정 바꾸기
kubectl edit configmap fortune-config                       # gzip on → gzip off
sleep 60
kubectl exec fortune-configmap-volume -c web-server -- cat /etc/nginx/conf.d/my-nginx-config.conf
kubectl exec fortune-configmap-volume -c web-server -- nginx -s reload
curl -H "Accept-Encoding: gzip" -I localhost:8080          # gzip 사라짐

# 4) Secret
kubectl create secret generic fortune-https \
  --from-file=fortune-https/https.key --from-file=fortune-https/https.cert --from-file=fortune-https/foo
kubectl get secret fortune-https -o jsonpath='{.data.foo}' | base64 -d    # 누구나 디코딩 가능!
# nginx가 443(SSL)도 받도록 ConfigMap의 설정 파일을 ssl.conf 내용으로 교체
kubectl create configmap fortune-config --from-file=my-nginx-config.conf=ssl.conf \
  --from-literal=sleep-interval=25 --dry-run=client -o yaml | kubectl apply -f -
kubectl create -f fortune-pod-https.yaml
kubectl port-forward fortune-https 8443:443 &
curl -k https://localhost:8443
kubectl exec fortune-https -c web-server -- mount | grep certs           # tmpfs 확인

# 5) Downward API
cd ../Chapter08
kubectl create -f downward-api-env.yaml
kubectl exec downward -- env | grep -E 'POD_|NODE_|CONTAINER_'
kubectl delete pod downward                             # 다음 예제도 이름이 downward
kubectl create -f downward-api-volume.yaml
kubectl exec downward -- ls /etc/downward
kubectl exec downward -- cat /etc/downward/labels

# 정리
kubectl delete pod --all; kubectl delete cm fortune-config; kubectl delete secret fortune-https
```

---

## 정리
- 설정 전달: args, env, 파일. 이미지는 그대로, 환경마다 설정만 바꾼다.
- **ConfigMap**: env(`configMapKeyRef`, `envFrom`), args(`$(VAR)`), 볼륨 파일. 볼륨은 자동 갱신, env는 갱신 안 됨.
- **Secret**: Base64(암호화 아님), 노드 메모리(tmpfs)에만 저장. 볼륨으로 쓰는 것을 권장. `imagePullSecrets`.
- **Downward API**: Pod 이름·IP·노드·리소스·라벨을 env/파일로.
- Pod 안에서 API 서버 호출: `https://kubernetes` + ca.crt + token (권한은 RBAC).

## 퀴즈
1. Dockerfile의 ENTRYPOINT와 CMD는 Pod spec의 어느 필드로 덮어쓰나?
2. ConfigMap 값을 바꿨는데 환경변수가 그대로다. 왜인가?
3. Secret의 값이 Base64로 저장된다는 것은 안전하다는 뜻인가?
4. Pod의 라벨을 앱이 읽으려면 Downward API의 어떤 방식을 써야 하나?
5. Pod 안에서 API 서버의 주소는?

<details><summary>정답</summary>

1. ENTRYPOINT → `command`, CMD → `args`.
2. 환경변수는 컨테이너 시작 시에만 설정된다. 컨테이너를 재시작해야 바뀐다.
3. 아니다. Base64는 인코딩일 뿐이며, 누구나 디코딩할 수 있다.
4. downwardAPI 볼륨 (라벨·어노테이션은 환경변수로 노출할 수 없다).
5. `https://kubernetes` (또는 `KUBERNETES_SERVICE_HOST` 환경변수).
</details>

## 다음 시간 예고
서비스를 멈추지 않고 새 버전으로 바꾸는 **Deployment와 롤링 업데이트**를 배웁니다.
