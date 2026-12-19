# Day 13. 고급 스케줄링, 앱 개발 모범 사례, 쿠버네티스 확장

## 학습 목표

1. Taint와 Toleration으로 특정 노드에 Pod가 오지 못하게 막을 수 있다.
2. Node Affinity, Pod Affinity / Anti-Affinity로 Pod 배치를 조절할 수 있다.
3. Pod의 생명주기(init 컨테이너, 훅, 종료 과정)를 이해하고 우아한 종료를 구현할 수 있다.
4. 쿠버네티스 친화적인 앱을 만드는 원칙을 안다.
5. CRD와 오퍼레이터, Helm의 개념을 안다.

---

## 1. Taint와 Toleration (16.1절)

- **Taint** (노드에 붙임): "이 조건을 견딜 수 있는 Pod만 와라"
- **Toleration** (Pod에 붙임): "나는 그 Taint를 견딜 수 있다"

![그림 16.1](./images/fig16_01.png)
_📖 Kubernetes in Action 그림 16.1 (p.459) — 마스터 노드의 Taint(NoSchedule)를 견디는(Toleration) 시스템 Pod만 마스터에 배치된다. Toleration이 없는 일반 Pod는 Taint 없는 노드로만 간다_

```bash
kubectl describe node <control-plane 노드> | grep Taints
# Taints: node-role.kubernetes.io/control-plane:NoSchedule   (책: .../master)

kubectl taint node <노드> node-type=production:NoSchedule
```

```yaml
# Chapter16/production-deployment.yaml (일부)
tolerations:
  - key: node-type
    operator: Equal
    value: production
    effect: NoSchedule
```

| effect             | 의미                                       |
| ------------------ | ------------------------------------------ |
| `NoSchedule`       | 견디지 못하면 배치 안 함                   |
| `PreferNoSchedule` | 가능하면 배치 안 함                        |
| `NoExecute`        | 배치 안 함 + **이미 실행 중인 Pod도 퇴출** |

- 노드 장애 시 쿠버네티스가 `node.kubernetes.io/unreachable:NoExecute` Taint를 붙이고, Pod는 기본 `tolerationSeconds: 300` (5분) 후 다른 노드로 옮겨집니다.

> ⚠️ Toleration은 "가도 된다"일 뿐 "그 노드로 가라"가 아닙니다. 특정 노드로 **보내려면** Affinity를 함께 쓰세요.

---

## 2. Node Affinity (16.2절)

`nodeSelector`(Day 3)의 강화판. 필수/선호 조건, 다양한 연산자.

![그림 16.2](./images/fig16_02.png)
_📖 Kubernetes in Action 그림 16.2 (p.465) — gpu=true 노드 친화성을 요구하는 Pod는 그 라벨이 있는 노드에만, 친화성이 없는 Pod는 아무 노드에나_

```yaml
# Chapter16/kubia-gpu-nodeaffinity.yaml (일부)
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution: # 필수 (배치 시점에만 검사)
      nodeSelectorTerms:
        - matchExpressions:
            - key: gpu
              operator: In
              values: ["true"]
```

**선호(preferred) + 가중치**

```yaml
# Chapter16/preferred-deployment.yaml (일부)
preferredDuringSchedulingIgnoredDuringExecution:
  - weight: 80
    preference:
      matchExpressions:
        - { key: availability-zone, operator: In, values: [zone1] }
  - weight: 20
    preference:
      matchExpressions:
        - { key: share-type, operator: In, values: [dedicated] }
```

![그림 16.3](./images/fig16_03.png)
_📖 Kubernetes in Action 그림 16.3 (p.467) — 선호도 가중치로 노드 우선순위 결정: zone1+dedicated(최우선) > zone1+shared > zone2+dedicated > zone2+shared_

> `IgnoredDuringExecution` = 이미 실행 중인 Pod는 노드 라벨이 바뀌어도 옮기지 않음.

---

## 3. Pod Affinity / Anti-Affinity (16.3절)

노드 라벨이 아니라 **다른 Pod의 위치**를 기준으로 배치합니다.

### 3.1 Pod Affinity: 가까이 놓기

프론트엔드를 백엔드와 **같은 노드에** 두어 네트워크 지연을 줄이고 싶을 때.

```yaml
# Chapter16/frontend-podaffinity-host.yaml (일부)
affinity:
  podAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - topologyKey: kubernetes.io/hostname # "같은 노드"의 기준
        labelSelector:
          matchLabels:
            app: backend
```

![그림 16.4](./images/fig16_04.png)
_📖 Kubernetes in Action 그림 16.4 (p.469) — Pod Affinity: 모든 프론트엔드 Pod가 app=backend Pod가 있는 노드에만 배치된다_

### 3.2 topologyKey: "가까이"의 범위

| topologyKey                     | 같은 …    |
| ------------------------------- | --------- |
| `kubernetes.io/hostname`        | 노드      |
| `topology.kubernetes.io/zone`   | 가용 영역 |
| `topology.kubernetes.io/region` | 리전      |
| 직접 만든 라벨 (예: `rack`)     | 랙        |

![그림 16.5](./images/fig16_05.png)
_📖 Kubernetes in Action 그림 16.5 (p.472) — topologyKey: rack → 백엔드 Pod가 있는 랙(rack2)의 아무 노드에 프론트엔드를 배치_

![그림 16.6](./images/fig16_06.png)
_📖 Kubernetes in Action 그림 16.6 (p.473) — preferred Pod Affinity: 스케줄러는 백엔드가 있는 Node 2를 선호하지만, Node 1에도 배치할 수 있다_

### 3.3 Pod Anti-Affinity: 떨어뜨려 놓기

같은 앱의 복제본을 **서로 다른 노드/영역에** 흩어 놓아 장애에 대비할 때.

```yaml
# Chapter16/frontend-podantiaffinity-host.yaml (일부)
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - topologyKey: kubernetes.io/hostname
        labelSelector:
          matchLabels:
            app: frontend
```

![그림 16.7](./images/fig16_07.png)
_📖 Kubernetes in Action 그림 16.7 (p.474) — Pod Anti-Affinity: app=foo Pod가 있는 노드에는 이 Pod들이 배치되지 않는다_

> 💡 최신 버전에서 "골고루 흩어 놓기"는 `topologySpreadConstraints` 가 더 간편합니다.

---

## 4. 앱 개발 모범 사례 (17장)

### 4.1 전체 그림

![그림 17.1](./images/fig17_01.png)
_📖 Kubernetes in Action 그림 17.1 (p.478) — 일반적인 앱을 구성하는 리소스: 개발자가 정의(Deployment, Pod 템플릿, ConfigMap, Service…), 관리자가 미리 생성(SA, Secret, StorageClass, LimitRange, Quota), 실행 중 자동 생성(ReplicaSet, Pod, PV, Endpoints)_

### 4.2 앱은 언제든 죽고 옮겨질 수 있다 (17.2절)

- Pod는 노드를 옮길 수 있고, **IP와 호스트 이름이 바뀝니다** (StatefulSet 제외).
- 컨테이너가 재시작되면 **파일시스템에 쓴 내용은 사라집니다.**

![그림 17.2](./images/fig17_02.png)
_📖 Kubernetes in Action 그림 17.2 (p.481) — 컨테이너의 쓰기 가능 레이어에 쓴 파일은 컨테이너가 재시작되면 사라진다_

![그림 17.3](./images/fig17_03.png)
_📖 Kubernetes in Action 그림 17.3 (p.481) — 볼륨에 쓰면 컨테이너가 재시작되어도 새 프로세스가 데이터를 읽을 수 있다_

- 하지만 볼륨에 상태를 남기면, **데이터가 깨져서 계속 크래시**할 수도 있습니다 (양날의 검).
- 계속 크래시하는 Pod는 ReplicaSet이 **다른 노드로 옮겨 주지 않습니다** (Pod는 살아 있으니까).

![그림 17.4](./images/fig17_04.png)
_📖 Kubernetes in Action 그림 17.4 (p.482) — ReplicaSet은 죽어 있는(CrashLoopBackOff) Pod를 다시 스케줄하지 않는다: 원하는 3개 중 실제로 일하는 것은 2개_

### 4.3 시작 순서 다루기 (17.2.3)

- 쿠버네티스는 **Pod 간 시작 순서**를 보장하지 않습니다.
- **init 컨테이너**: 앱 컨테이너보다 먼저, 하나씩 순서대로 실행되고 성공해야 앱 컨테이너가 시작.

```yaml
# Chapter17/fortune-client.yaml (일부)
initContainers:
  - name: init
    image: busybox
    command:
      [
        "sh",
        "-c",
        "while true; do echo 'Waiting for fortune service...'; wget http://fortune -q -T 1 -O /dev/null >/dev/null 2>/dev/null && break; sleep 1; done; echo 'Service is up! Starting main container.'",
      ]
```

> 그래도 근본적으로는 **앱이 의존 서비스가 없어도 견디도록**(재시도) 만들고, 준비될 때까지 Readiness Probe로 Not Ready 상태를 알리세요.

### 4.4 생명주기 훅 (17.2.4)

| 훅          | 시점                                                                   |
| ----------- | ---------------------------------------------------------------------- |
| `postStart` | 컨테이너 시작 직후 (메인 프로세스와 병렬). 끝날 때까지 Running이 안 됨 |
| `preStop`   | 컨테이너 종료 직전. SIGTERM 보내기 전에 실행                           |

```yaml
# Chapter17/pre-stop-hook-httpget.yaml (일부)
lifecycle:
  preStop:
    httpGet:
      port: 8080
      path: shutdown
```

### 4.5 Pod 종료 과정 (17.2.5)

1. Pod 삭제 요청 → `deletionTimestamp` 설정, Terminating 상태
2. **preStop 훅** 실행 (있으면)
3. 메인 프로세스에 **SIGTERM**
4. `terminationGracePeriodSeconds` (기본 30초) 기다림
5. 아직 살아 있으면 **SIGKILL**

![그림 17.5](./images/fig17_05.png)
_📖 Kubernetes in Action 그림 17.5 (p.489) — 컨테이너 종료 순서: 유예 기간 시작 → preStop 훅 → SIGTERM → 유예 기간이 끝나면 SIGKILL_

> 앱 종료 시 중요한 데이터 이관이 필요하다면 SIGTERM 처리에 맡기지 말고, 별도 Job이나 전용 Pod로 처리하세요.

![그림 17.6](./images/fig17_06.png)
_📖 Kubernetes in Action 그림 17.6 (p.492) — StatefulSet 스케일 다운 후 남은 PVC의 데이터를 전용 Job Pod가 남은 Pod로 옮긴다_

### 4.6 요청이 끊기지 않게 종료하기 (17.3절)

Pod를 지우면 **두 갈래의 일이 동시에** 일어납니다:

- (A) Kubelet이 컨테이너를 종료
- (B) Endpoints 컨트롤러 → kube-proxy가 모든 노드의 iptables에서 Pod 제거

![그림 17.7](./images/fig17_07.png)
_📖 Kubernetes in Action 그림 17.7 (p.493) — Pod 삭제 시: A) Kubelet이 컨테이너 종료, B) Endpoints 컨트롤러가 엔드포인트 제거 → 각 노드 kube-proxy가 iptables 갱신_

(B)가 (A)보다 **늦으면**, 이미 종료 중인 Pod로 요청이 가서 **연결 거부** 에러가 납니다.

![그림 17.8](./images/fig17_08.png)
_📖 Kubernetes in Action 그림 17.8 (p.494) — 시간 순서: 컨테이너는 SIGTERM을 받고 바로 종료됐는데, iptables 갱신은 아직 안 끝났다_

**해결책**: SIGTERM을 받아도 **몇 초 기다렸다가** 종료.

```yaml
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 5"] # ⚠️ 최신 버전: sleep 액션도 지원 (preStop: sleep: seconds: 5)
```

![그림 17.9](./images/fig17_09.png)
_📖 Kubernetes in Action 그림 17.9 (p.496) — SIGTERM 수신 → 몇 초 대기(iptables 갱신 시간) → 새 연결 받지 않기 → 진행 중 요청 완료 → keep-alive 연결 닫기 → 종료_

### 4.7 관리하기 쉬운 앱 만들기 (17.4절)

| 원칙        | 내용                                                                                     |
| ----------- | ---------------------------------------------------------------------------------------- |
| 작은 이미지 | 필요한 것만. 하지만 디버깅 도구가 전혀 없으면 곤란 (최신: `kubectl debug` 임시 컨테이너) |
| 태그        | **`latest` 금지**, 버전 태그 사용. latest를 쓰면 `imagePullPolicy: Always` 로 동작       |
| 라벨        | 리소스마다 앱, 계층, 환경, 버전, 릴리스 라벨                                             |
| 어노테이션  | 담당자, 연락처, 설명                                                                     |
| 종료 메시지 | 컨테이너가 죽은 이유를 `/dev/termination-log` 에 기록 → `kubectl describe` 에 표시       |
| 로그        | **표준 출력(stdout)으로**. 파일로 쓰면 `kubectl logs` 로 볼 수 없음                      |

**중앙 집중 로깅**: Pod가 지워지면 로그도 사라지므로, 클러스터 수준 로그 수집이 필요합니다.

![그림 17.10](./images/fig17_10.png)
_📖 Kubernetes in Action 그림 17.10 (p.501) — 노드마다 FluentD(DaemonSet)가 컨테이너 로그를 모아 ElasticSearch에 저장, Kibana로 조회_

> 현재는 Fluent Bit, Loki/Grafana, OpenTelemetry 등도 많이 씁니다.

### 4.8 개발·테스트 팁 (17.5절)

- 개발 중에는 로컬에서 실행하고, 필요한 Service는 `kubectl port-forward` 로 연결.
- 로컬 클러스터(minikube, kind)로 빠르게 반복.
- YAML은 Git에 저장하고 `kubectl apply` 로 배포 (GitOps: Argo CD, Flux).

---

## 5. 쿠버네티스 확장 (18장, 개요)

### 5.1 CustomResourceDefinition (CRD)

나만의 리소스 종류를 추가합니다. 예: `kind: Website` 를 만들면 자동으로 Deployment와 Service가 생기게.

![그림 18.1](./images/fig18_01.png)
_📖 Kubernetes in Action 그림 18.1 (p.510) — Website 객체 하나를 만들면 Service와 웹 서버 Pod가 생겨야 한다_

```yaml
# Chapter18/website-crd.yaml (최신: apiextensions.k8s.io/v1, schema 필수)
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: websites.extensions.example.com
spec:
  group: extensions.example.com
  scope: Namespaced
  names: { kind: Website, singular: website, plural: websites }
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          x-kubernetes-preserve-unknown-fields: true
```

### 5.2 커스텀 컨트롤러 (= 오퍼레이터의 기본)

CRD만으로는 데이터를 저장할 뿐입니다. **컨트롤러**가 그 객체를 watch하고 실제 리소스를 만들어야 합니다.

![그림 18.2](./images/fig18_02.png)
_📖 Kubernetes in Action 그림 18.2 (p.513) — Website 컨트롤러가 Website 객체를 watch하고 Deployment와 Service를 만든다_

![그림 18.3](./images/fig18_03.png)
_📖 Kubernetes in Action 그림 18.3 (p.514) — Website 컨트롤러는 같은 Pod의 앰배서더 컨테이너(kubectl proxy)를 통해 API 서버와 대화한다_

![그림 18.4](./images/fig18_04.png)
_📖 Kubernetes in Action 그림 18.4 (p.515) — Website 객체로 만들어진 Pod: git-sync 컨테이너가 저장소를 클론해 emptyDir에 두고, 웹 서버가 서비스_

> 이렇게 **운영 지식을 코드(컨트롤러)로 만든 것**을 **오퍼레이터(Operator)** 라고 부릅니다. 예: Prometheus Operator, 각종 DB 오퍼레이터. 만들 때는 Kubebuilder, Operator SDK를 씁니다.

### 5.3 API 서버 확장과 Service Catalog

![그림 18.5](./images/fig18_05.png)
_📖 Kubernetes in Action 그림 18.5 (p.518) — API 서버 집계(Aggregation): 커스텀 API 서버를 메인 API 서버 뒤에 붙인다_

![그림 18.6](./images/fig18_06.png)
_📖 Kubernetes in Action 그림 18.6 (p.520) — Service Catalog의 리소스 관계: ClusterServiceBroker → ClusterServiceClass → ServiceInstance → ServiceBinding → 클라이언트 Pod_

![그림 18.7](./images/fig18_07.png)
_📖 Kubernetes in Action 그림 18.7 (p.521) — Service Catalog 구조: 외부 브로커가 DB 같은 서비스를 프로비저닝하고 Pod가 사용_

> ⚠️ Service Catalog 프로젝트는 현재 중단(아카이브)되었습니다. 개념만 참고하세요.

### 5.4 쿠버네티스 위의 플랫폼

**OpenShift**: 템플릿, 소스에서 이미지 빌드(BuildConfig), 자동 배포(DeploymentConfig) 등 개발자 편의 기능.

![그림 18.8](./images/fig18_08.png)
_📖 Kubernetes in Action 그림 18.8 (p.528) — OpenShift 템플릿: 파라미터 값을 넣어 처리하면 실제 리소스가 만들어진다_

![그림 18.9](./images/fig18_09.png)
_📖 Kubernetes in Action 그림 18.9 (p.530) — OpenShift의 BuildConfig와 DeploymentConfig: Git → 빌드 → 이미지 → 자동 배포_

**Helm**: 쿠버네티스의 **패키지 매니저**. 여러 YAML을 **차트(Chart)** 로 묶고 값(values)만 바꿔 설치.

![그림 18.10](./images/fig18_10.png)
_📖 Kubernetes in Action 그림 18.10 (p.532) — Helm 개요: helm CLI가 차트와 설정을 합쳐 릴리스를 만들고, 클러스터에 리소스를 생성_

> ⚠️ 최신 버전: 그림의 **Tiller**(클러스터 안의 서버)는 Helm 3에서 제거되었습니다. 지금은 helm CLI가 API 서버와 직접 통신합니다.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-redis bitnami/redis --set auth.enabled=false
helm list; helm uninstall my-redis
```

---

## 6. 실습 (20분)

```bash
cd ..                          # education 폴더에서 시작 → 예제 코드 루트

# 1) Taint & Toleration
kubectl get nodes
kubectl taint node <워커1> node-type=production:NoSchedule
kubectl create deployment test --image=busybox --replicas=5 -- sleep 99999
kubectl get po -o wide                   # 워커1에는 배치되지 않음
kubectl delete deployment test

# 2) Node Affinity
kubectl label node <워커2> gpu=true
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: kubia-gpu
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - {key: gpu, operator: In, values: ["true"]}
  containers:
  - image: luksa/kubia
    name: kubia
EOF
kubectl get po kubia-gpu -o wide         # 워커2

# 3) Pod Anti-Affinity: 복제본을 노드마다 하나씩
kubectl taint node <워커1> node-type-     # 실습 1의 taint 제거
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 4
  selector:
    matchLabels: {app: frontend}
  template:
    metadata:
      labels: {app: frontend}
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - topologyKey: kubernetes.io/hostname
            labelSelector:
              matchLabels: {app: frontend}
      containers:
      - name: main
        image: busybox
        args: [sleep, "99999"]
EOF
kubectl get po -l app=frontend -o wide   # 워커 수만큼만 Running, 나머지는 Pending
kubectl describe po <Pending pod> | tail -3

# 4) init 컨테이너
kubectl apply -f Chapter17/fortune-client.yaml
kubectl get po fortune-client            # Init:0/1
kubectl logs fortune-client -c init
kubectl apply -f Chapter17/fortune-server.yaml
kubectl get po fortune-client -w         # 서버가 뜨면 Running

# 5) 종료 메시지
kubectl apply -f Chapter17/termination-message.yaml
kubectl describe po pod-with-termination-message | grep -A3 "Last State"

# 정리
kubectl delete deployment frontend; kubectl delete po --all; kubectl delete svc fortune
kubectl label node <워커2> gpu-
```

---

## 과정 전체 정리

| Day | 핵심 한 줄                                                             |
| --- | ---------------------------------------------------------------------- |
| 1   | 컨테이너는 격리된 프로세스, 쿠버네티스는 원하는 상태를 유지하는 플랫폼 |
| 2   | 이미지 → 레지스트리 → Pod, Service로 노출, scale로 확장                |
| 3   | Pod는 같은 노드에서 함께 도는 컨테이너 묶음, 라벨이 모든 것을 연결     |
| 4   | Probe로 건강 검사, ReplicaSet·DaemonSet·Job·CronJob으로 관리           |
| 5   | Service(ClusterIP/NodePort/LB)와 Ingress, Readiness Probe              |
| 6   | Volume, PV/PVC, StorageClass로 데이터 보존                             |
| 7   | ConfigMap·Secret으로 설정 분리, Downward API                           |
| 8   | Deployment로 무중단 롤링 업데이트와 롤백                               |
| 9   | StatefulSet으로 고정 이름·전용 저장소                                  |
| 10  | 모든 구성요소는 API 서버를 watch하며 협력                              |
| 11  | RBAC, securityContext, Pod Security, NetworkPolicy                     |
| 12  | requests/limits, QoS, Quota, HPA                                       |
| 13  | Taint/Affinity, 우아한 종료, CRD·오퍼레이터·Helm                       |

## 퀴즈

1. Toleration만 있고 Affinity가 없으면 Pod는 Taint가 있는 노드로 "반드시" 가나?
2. 웹 서버 복제본 3개를 반드시 서로 다른 노드에 두려면?
3. 컨테이너의 메인 프로세스에 SIGTERM을 보낸 뒤 30초 지나도 살아 있으면?
4. Pod 삭제 직후 일부 요청이 "connection refused" 로 실패한다. 원인과 해결책은?
5. CRD만 만들고 컨트롤러가 없으면 어떻게 되나?

<details><summary>정답</summary>

1. 아니다. 그 노드에 갈 수 있게 될 뿐, 다른 노드에도 배치될 수 있다.
2. Pod Anti-Affinity(topologyKey: kubernetes.io/hostname, required) 또는 topologySpreadConstraints.
3. SIGKILL로 강제 종료된다 (terminationGracePeriodSeconds 기본 30초).
4. 컨테이너 종료가 iptables 갱신보다 빨랐다. preStop에서 몇 초 기다리거나, SIGTERM 후 잠시 대기하고 종료하도록 한다.
5. 객체를 만들고 조회할 수는 있지만(etcd에 저장), 그에 따라 실제로 아무 일도 일어나지 않는다.
</details>
