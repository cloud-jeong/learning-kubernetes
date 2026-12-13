# Day 9. StatefulSet: 상태가 있는 앱 실행하기

> 책 범위: 10장 StatefulSets: deploying replicated stateful applications
> 실습 코드: `../Chapter10/` (이 `education` 폴더 기준 경로)

## 학습 목표
1. ReplicaSet으로 데이터베이스 같은 상태 있는(stateful) 앱을 복제하기 어려운 이유를 설명할 수 있다.
2. StatefulSet이 보장하는 것(고정 이름, 고정 스토리지, 순서)을 안다.
3. Headless Service와 StatefulSet으로 각 Pod를 DNS 이름으로 찾을 수 있다.
4. StatefulSet의 스케일 다운·노드 장애 시 동작을 이해한다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 8 복습 |
| 0:05–0:20 | 문제: 상태 있는 Pod 복제의 어려움 |
| 0:20–0:40 | StatefulSet의 보장: 정체성, 스토리지, 순서 |
| 0:40–0:50 | 피어 찾기(DNS SRV), 노드 장애 처리 |
| 0:50–0:55 | 휴식 |
| 0:55–1:25 | 실습 |
| 1:25–1:30 | 정리 & 퀴즈 |

---

## 1. 상태 있는 Pod를 복제하기 (10.1절)

### 1.1 ReplicaSet의 한계: 스토리지
ReplicaSet은 **하나의 템플릿**으로 Pod를 찍어 냅니다. 템플릿에 PVC를 적으면 **모든 Pod가 같은 PVC**를 씁니다.

![그림 10.1](./images/fig10_01.png)
*📖 Kubernetes in Action 그림 10.1 (p.281) — 같은 ReplicaSet의 모든 Pod는 같은 PVC와 PV를 사용한다*

DB 복제본마다 **자기만의 저장소**가 필요한데... 우회 방법들:

![그림 10.2](./images/fig10_02.png)
*📖 Kubernetes in Action 그림 10.2 (p.282) — Pod 하나마다 ReplicaSet을 하나씩 만들기 → 관리가 번거롭고 스케일 불가*

![그림 10.3](./images/fig10_03.png)
*📖 Kubernetes in Action 그림 10.3 (p.282) — 하나의 볼륨 안에서 Pod마다 다른 디렉터리를 쓰기 → Pod 간 조율이 필요하고, 저장소가 병목*

### 1.2 ReplicaSet의 한계: 고정된 정체성
- 클러스터형 DB(예: 복제 구성 MongoDB, ZooKeeper, etcd)는 멤버가 **서로의 주소를 설정 파일에** 가지고 있습니다.
- ReplicaSet의 Pod는 교체되면 **이름과 IP가 바뀝니다.**

![그림 10.4](./images/fig10_04.png)
*📖 Kubernetes in Action 그림 10.4 (p.283) — Pod마다 Service와 ReplicaSet을 하나씩 두어 고정 주소를 주는 방법 → 역시 번거롭다*

→ 이 문제를 해결하려고 나온 것이 **StatefulSet**입니다.

---

## 2. StatefulSet 이해하기 (10.2절)

### 2.1 가축(Cattle) vs 애완동물(Pet)
| | 가축 (ReplicaSet) | 애완동물 (StatefulSet) |
|---|---|---|
| 개체 구분 | 이름 없음, 모두 같음 | 각자 이름이 있음 |
| 하나가 죽으면 | 아무 새 것으로 교체 | **같은 이름·같은 저장소**를 가진 새 것으로 교체 |
| 예 | 웹 서버, API 서버 | 데이터베이스, 메시지 큐, ZooKeeper |

### 2.2 안정적인 네트워크 정체성
- Pod 이름이 `<StatefulSet 이름>-<순번>`: `kubia-0`, `kubia-1`, `kubia-2` …

![그림 10.5](./images/fig10_05.png)
*📖 Kubernetes in Action 그림 10.5 (p.285) — StatefulSet의 Pod는 예측 가능한 이름(A-0, A-1, A-2)을 가진다. ReplicaSet은 랜덤(A-fewrb …)*

- **Headless Service**(Day 5)를 함께 만들어야 하고(`serviceName`), 각 Pod는 고유 DNS 이름을 받습니다:
  `kubia-0.kubia.default.svc.cluster.local`

![그림 10.6](./images/fig10_06.png)
*📖 Kubernetes in Action 그림 10.6 (p.286) — StatefulSet은 사라진 Pod를 같은 이름(A-1)으로 다시 만든다. ReplicaSet은 다른 이름(B-wieq9)으로 만든다*

### 2.3 스케일링 순서
- 스케일 업: 다음 번호(`-3`)를 만듦.
- 스케일 다운: **가장 큰 번호부터** 지움. 한 번에 하나씩 (데이터 복제가 따라올 시간을 주기 위해).
- 비정상 Pod가 있으면 스케일 다운하지 않음.

![그림 10.7](./images/fig10_07.png)
*📖 Kubernetes in Action 그림 10.7 (p.287) — StatefulSet은 항상 가장 큰 순번의 Pod(A-2)부터 지운다*

### 2.4 Pod마다 전용 저장소: volumeClaimTemplates
StatefulSet은 Pod를 만들 때 **PVC도 함께** 만듭니다. `data-kubia-0`, `data-kubia-1` …

![그림 10.8](./images/fig10_08.png)
*📖 Kubernetes in Action 그림 10.8 (p.288) — StatefulSet은 Pod와 PVC를 함께 만든다: A-0 ↔ PVC A-0 ↔ PV*

**스케일 다운 시 PVC는 지우지 않습니다.** 다시 스케일 업하면 같은 PVC를 다시 붙입니다 → 실수로 줄였다가 늘려도 데이터 보존.

![그림 10.9](./images/fig10_09.png)
*📖 Kubernetes in Action 그림 10.9 (p.289) — 스케일 다운해도 PVC는 남아 있고, 다시 스케일 업하면 새 Pod A-1이 같은 PVC를 다시 사용한다*

> PVC는 수동으로 지워야 합니다. (⚠️ 최신 버전: `persistentVolumeClaimRetentionPolicy` 로 자동 삭제 설정 가능)

### 2.5 StatefulSet의 보장: "최대 하나(at-most-one)"
같은 정체성(이름+PVC)을 가진 Pod가 **동시에 두 개 실행되는 일이 없도록** 보장합니다.
→ 그래서 노드가 응답이 없을 때, 옛 Pod가 **확실히 죽었다고 확인되기 전까지** 대체 Pod를 만들지 않습니다 (5절 참고).

---

## 3. StatefulSet 사용하기 (10.3절)

### 3.1 예제 앱 (kubia-pet)
- `POST /` → 요청 본문을 `/var/data/kubia.txt` 에 저장
- `GET /` → 호스트 이름과 저장된 데이터를 반환

### 3.2 YAML
```yaml
# Chapter10/kubia-service-headless.yaml
apiVersion: v1
kind: Service
metadata:
  name: kubia
spec:
  clusterIP: None          # Headless
  selector:
    app: kubia
  ports:
  - name: http
    port: 80
---
# Chapter10/kubia-statefulset.yaml (최신 apiVersion)
apiVersion: apps/v1          # 책: apps/v1beta1
kind: StatefulSet
metadata:
  name: kubia
spec:
  serviceName: kubia         # 위의 Headless Service
  replicas: 2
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
        image: luksa/kubia-pet
        ports:
        - name: http
          containerPort: 8080
        volumeMounts:
        - name: data
          mountPath: /var/data
  volumeClaimTemplates:      # Pod마다 PVC 생성
  - metadata:
      name: data
    spec:
      resources:
        requests:
          storage: 1Mi
      accessModes:
      - ReadWriteOnce
```
- Pod는 **하나씩 순서대로** 생성됩니다 (`kubia-0` 이 Ready가 된 뒤 `kubia-1`). 동시에 띄우면 경쟁 상태가 생길 수 있는 클러스터 앱을 위해. (`podManagementPolicy: Parallel` 로 변경 가능)

### 3.3 API 서버 프록시로 개별 Pod 접근
```bash
kubectl proxy &
curl localhost:8001/api/v1/namespaces/default/pods/kubia-0/proxy/
curl -X POST -d "Hey there! This greeting was submitted to kubia-0." \
     localhost:8001/api/v1/namespaces/default/pods/kubia-0/proxy/
```

![그림 10.10](./images/fig10_10.png)
*📖 Kubernetes in Action 그림 10.10 (p.296) — curl → kubectl proxy → API 서버 → Pod로 연결되는 경로*

### 3.4 Pod를 지워도 데이터는 그대로
```bash
kubectl delete po kubia-0
kubectl get po -w                 # 같은 이름 kubia-0 으로 다시 생성 (다른 노드일 수도)
curl localhost:8001/api/v1/namespaces/default/pods/kubia-0/proxy/   # 저장했던 데이터 그대로
```

![그림 10.11](./images/fig10_11.png)
*📖 Kubernetes in Action 그림 10.11 (p.298) — 상태 있는 Pod는 다른 노드로 옮겨질 수 있지만, 이름·호스트 이름·스토리지는 유지된다*

---

## 4. 피어 찾기 (10.4절)
클러스터 앱의 각 멤버는 다른 멤버들을 찾아야 합니다. **DNS SRV 레코드**를 쓰면 API 서버에 묻지 않아도 됩니다.

```bash
kubectl run -it srvlookup --image=tutum/dnsutils --rm --restart=Never -- dig SRV kubia.default.svc.cluster.local
# ;; ANSWER SECTION:
# k.d.s.c.l. 30 IN SRV 10 33 0 kubia-0.kubia.default.svc.cluster.local.
# k.d.s.c.l. 30 IN SRV 10 33 0 kubia-1.kubia.default.svc.cluster.local.
```

책의 예제(`kubia-pet-peers`)는 SRV 조회로 모든 피어에 요청을 보내 **전체 데이터를 모아** 돌려줍니다.

![그림 10.12](./images/fig10_12.png)
*📖 Kubernetes in Action 그림 10.12 (p.302) — 요청을 받은 Pod가 DNS SRV 조회로 피어를 찾고, 모든 피어의 데이터를 모아서 응답한다*

StatefulSet 업데이트: 현재 `apps/v1`은 `RollingUpdate` 전략을 지원하며, **큰 번호부터 하나씩** 교체합니다 (책 시절에는 수동 삭제 필요).

---

## 5. 노드 장애 처리 (10.5절)
노드가 갑자기 네트워크에서 끊기면:
1. 노드 상태 → `NotReady`, 그 노드의 Pod 상태 → `Unknown`.
2. 쿠버네티스는 Pod가 **진짜 죽었는지 알 수 없습니다** (네트워크만 끊긴 것일 수도).
3. StatefulSet은 at-most-one 보장 때문에 **대체 Pod를 만들지 않고 기다립니다.**
4. 일정 시간 후 Pod는 `Terminating` 이 되지만, Kubelet이 확인해 주기 전까지 실제로 지워지지 않습니다.
5. 관리자가 노드가 정말 죽었다고 확신하면 강제 삭제:
```bash
kubectl delete po kubia-0 --force --grace-period 0
```
> ⚠️ 노드가 정말 죽었는지 확실할 때만! 그렇지 않으면 같은 정체성의 Pod 두 개가 같은 데이터를 쓸 수 있습니다.

---

## 6. 실습 (30분)

```bash
cd ../Chapter10          # education 폴더에서 시작

# 1) Headless Service + StatefulSet
kubectl create -f kubia-service-headless.yaml
#   책의 kubia-statefulset.yaml을 apps/v1 형식(selector 추가)으로 고친 것
cat <<'YAML' | kubectl apply -f -
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: kubia
spec:
  serviceName: kubia
  replicas: 2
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
        image: luksa/kubia-pet
        ports:
        - name: http
          containerPort: 8080
        volumeMounts:
        - name: data
          mountPath: /var/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      resources:
        requests:
          storage: 1Mi
      accessModes: [ReadWriteOnce]
YAML
kubectl get po -w                       # kubia-0 → Ready → kubia-1 순서로 생성
kubectl get pvc                         # data-kubia-0, data-kubia-1

# 2) 데이터 쓰고 읽기
kubectl proxy &
curl localhost:8001/api/v1/namespaces/default/pods/kubia-0/proxy/
curl -X POST -d "Hey there! kubia-0" localhost:8001/api/v1/namespaces/default/pods/kubia-0/proxy/
curl localhost:8001/api/v1/namespaces/default/pods/kubia-1/proxy/      # kubia-1에는 데이터 없음

# 3) Pod 삭제 → 같은 이름, 같은 데이터
kubectl delete po kubia-0
kubectl get po -w
curl localhost:8001/api/v1/namespaces/default/pods/kubia-0/proxy/

# 4) 스케일 다운/업 → PVC 유지
kubectl scale sts kubia --replicas=1    # kubia-1 삭제
kubectl get po,pvc                      # data-kubia-1 남아 있음
kubectl scale sts kubia --replicas=3
kubectl get po,pvc

# 5) Pod별 DNS 이름과 SRV 레코드
kubectl run -it dns --image=busybox:1.28 --rm --restart=Never -- nslookup kubia-0.kubia
kubectl run -it srvlookup --image=tutum/dnsutils --rm --restart=Never -- dig SRV kubia.default.svc.cluster.local

# 정리 (PVC는 따로 지워야 함)
kubectl delete sts kubia; kubectl delete svc kubia; kubectl delete pvc data-kubia-0 data-kubia-1 data-kubia-2
```

---

## 정리
- ReplicaSet: 모든 Pod가 같은 PVC, 이름·IP가 바뀜 → 상태 있는 클러스터 앱에 부적합.
- **StatefulSet**: `이름-순번`, Headless Service로 Pod별 DNS, `volumeClaimTemplates` 로 Pod별 PVC.
- 생성은 0부터 순서대로, 삭제는 큰 번호부터. 스케일 다운해도 PVC는 남는다.
- at-most-one 보장 → 노드 장애 시 자동 대체하지 않음. 확실할 때만 `--force`.
- 피어 찾기: DNS SRV 레코드.

## 퀴즈
1. StatefulSet `db` 의 세 번째 Pod 이름과, Headless Service `db` 에서 그 Pod의 DNS 이름은?
2. replicas를 3 → 1로 줄이면 어떤 Pod가 지워지고, PVC는?
3. StatefulSet에 Headless Service가 필요한 이유는?
4. 노드가 끊겼는데 StatefulSet이 바로 새 Pod를 만들지 않는 이유는?
5. 웹 서버(무상태)에 StatefulSet을 쓸 필요가 있나?

<details><summary>정답</summary>

1. `db-2`, `db-2.db.<네임스페이스>.svc.cluster.local`.
2. `db-2`, `db-1` 순서로 지워지며, PVC는 남는다.
3. 각 Pod에 고유한 DNS 이름(A 레코드)을 주고, SRV 레코드로 피어를 찾게 하기 위해.
4. 같은 정체성의 Pod가 동시에 두 개 실행되지 않도록(at-most-one) 보장하기 위해. 옛 Pod가 살아서 같은 데이터를 쓰고 있을 수 있다.
5. 없다. 무상태 앱은 Deployment가 더 단순하고 빠르다.
</details>

## 다음 시간 예고
지금까지 쓴 리소스들이 **내부에서 어떻게 동작하는지** — API 서버, 스케줄러, 컨트롤러, Kubelet이 어떻게 협력하는지 살펴봅니다.
