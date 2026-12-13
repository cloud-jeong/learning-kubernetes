# Day 6. Volume: 컨테이너에 디스크 붙이기

> 책 범위: 6장 Volumes: attaching disk storage to containers
> 실습 코드: `../Chapter06/` (이 `education` 폴더 기준 경로)

## 학습 목표
1. 컨테이너 파일시스템이 재시작 시 사라지는 이유와 Volume의 필요성을 설명할 수 있다.
2. emptyDir, hostPath 볼륨을 사용할 수 있다.
3. PersistentVolume(PV) / PersistentVolumeClaim(PVC)으로 스토리지를 분리하는 이유를 안다.
4. StorageClass로 동적 프로비저닝을 할 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 5 복습 |
| 0:05–0:15 | Volume 개념과 종류 |
| 0:15–0:25 | emptyDir, gitRepo, hostPath |
| 0:25–0:35 | 영구 스토리지 직접 연결 (NFS, 클라우드 디스크) |
| 0:35–0:50 | PV, PVC, StorageClass, 동적 프로비저닝 |
| 0:50–0:55 | 휴식 |
| 0:55–1:25 | 실습: MongoDB 데이터 유지 |
| 1:25–1:30 | 정리 & 퀴즈 |

---

## 1. Volume 소개 (6.1절)

### 1.1 문제
- 컨테이너의 파일시스템은 **이미지에서 만들어지고**, 컨테이너가 재시작되면 **새로 만들어집니다.** 쓴 파일은 사라집니다.
- 같은 Pod의 컨테이너끼리도 파일시스템이 **따로**입니다.

![그림 6.1](./images/fig06_01.png)
*📖 Kubernetes in Action 그림 6.1 (p.161) — 같은 Pod의 컨테이너 3개가 저장소를 공유하지 않으면 각자 자기 파일만 볼 수 있다*

### 1.2 Volume
- **Pod의 일부**로 정의하고(spec.volumes), 각 컨테이너가 원하는 경로에 **마운트**(volumeMounts)합니다.
- Pod와 생명주기를 같이 합니다 (Pod가 만들어질 때 생기고, 삭제될 때 정리됨). **컨테이너가 재시작돼도 유지**됩니다.

![그림 6.2](./images/fig06_02.png)
*📖 Kubernetes in Action 그림 6.2 (p.161) — 컨테이너 3개가 볼륨 2개(publicHtml, logVol)를 각자 다른 경로에 마운트해 공유*

### 1.3 Volume 종류 (일부)
| 종류 | 설명 |
|---|---|
| `emptyDir` | 빈 디렉터리. Pod와 수명이 같음 |
| `hostPath` | 노드의 디렉터리를 마운트 |
| `gitRepo` | Git 저장소를 클론해서 채움 (⚠️ deprecated) |
| `nfs` | NFS 공유 |
| `gcePersistentDisk`, `awsElasticBlockStore`, `azureDisk` | 클라우드 디스크 (⚠️ 현재는 CSI 드라이버로 대체) |
| `configMap`, `secret`, `downwardAPI` | 설정·메타데이터를 파일로 노출 (Day 7) |
| `persistentVolumeClaim` | PV를 사용 (이 장의 핵심) |

---

## 2. 컨테이너 간 데이터 공유 (6.2절)

### 2.1 emptyDir
```yaml
# Chapter06/fortune-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: fortune
spec:
  containers:
  - image: luksa/fortune               # 10초마다 명언을 index.html에 씀
    name: html-generator
    volumeMounts:
    - name: html
      mountPath: /var/htdocs
  - image: nginx:alpine                # 그 파일을 웹으로 서비스
    name: web-server
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
      readOnly: true
    ports:
    - containerPort: 80
  volumes:
  - name: html
    emptyDir: {}                       # medium: Memory 로 하면 tmpfs(메모리)
```
> **사이드카 패턴**의 대표 예: 콘텐츠를 만드는 컨테이너 + 서비스하는 컨테이너.

### 2.2 gitRepo
![그림 6.3](./images/fig06_03.png)
*📖 Kubernetes in Action 그림 6.3 (p.166) — gitRepo 볼륨: 빈 디렉터리를 만들고 Git 저장소를 클론해 채운 뒤 컨테이너에 마운트*

> ⚠️ 최신 버전: gitRepo는 deprecated입니다. **initContainer** 에서 `git clone` 하여 emptyDir에 받는 방식이나, git-sync 사이드카를 쓰세요. 클론은 Pod 생성 시 한 번만 하므로, 계속 동기화하려면 사이드카가 필요합니다.

---

## 3. 노드의 파일 사용하기: hostPath (6.3절)

![그림 6.4](./images/fig06_04.png)
*📖 Kubernetes in Action 그림 6.4 (p.169) — hostPath 볼륨은 워커 노드의 파일·디렉터리를 컨테이너 파일시스템에 마운트한다*

- 같은 노드의 Pod끼리 같은 파일을 봄. Pod가 지워져도 파일은 **노드에** 남음.
- 하지만 Pod가 **다른 노드로 옮겨지면 데이터를 못 봄** → DB 저장소로 쓰면 안 됨.
- 주 용도: 노드의 로그·설정을 읽는 시스템 Pod (kube-system의 Pod들이 많이 사용).
- 보안상 위험하므로 일반 앱에서는 피하세요.

---

## 4. 영구 스토리지 (6.4절)
노드와 상관없이 데이터가 유지되려면 **네트워크 스토리지**(NFS, 클라우드 디스크)가 필요합니다.

![그림 6.5](./images/fig06_05.png)
*📖 Kubernetes in Action 그림 6.5 (p.172) — MongoDB 컨테이너 하나가 외부 GCE Persistent Disk를 참조하는 볼륨을 마운트*

```yaml
# Chapter06/mongodb-pod-gcepd.yaml (일부)
volumes:
- name: mongodb-data
  gcePersistentDisk:
    pdName: mongodb
    fsType: ext4
```

**문제점**: Pod 정의에 **인프라 정보(디스크 이름, NFS 서버 IP)** 가 들어갑니다.
- 개발자가 스토리지 인프라를 알아야 함
- 클러스터(클라우드)를 바꾸면 Pod YAML도 바꿔야 함 → 이식성 ↓

---

## 5. PersistentVolume과 PersistentVolumeClaim (6.5절)

### 5.1 역할 분리
| 누가 | 무엇을 |
|---|---|
| **클러스터 관리자** | 실제 스토리지를 준비하고 **PersistentVolume(PV)** 으로 등록 |
| **개발자** | "10GiB, 읽기·쓰기 가능한 저장소가 필요해요" → **PersistentVolumeClaim(PVC)** 생성 |
| **쿠버네티스** | 조건에 맞는 PV를 찾아 PVC에 **바인딩** |
| **Pod** | 볼륨에서 PVC 이름만 참조 |

![그림 6.6](./images/fig06_06.png)
*📖 Kubernetes in Action 그림 6.6 (p.176) — 관리자가 NFS 등을 PV로 등록 → 사용자가 PVC 생성 → 쿠버네티스가 PV를 찾아 바인딩 → Pod가 PVC를 참조*

### 5.2 PV 만들기 (관리자)
```yaml
# Chapter06/mongodb-pv-hostpath.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mongodb-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  - ReadOnlyMany
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /tmp/mongodb
```

![그림 6.7](./images/fig06_07.png)
*📖 Kubernetes in Action 그림 6.7 (p.179) — PV는 노드처럼 네임스페이스에 속하지 않는 클러스터 리소스. Pod와 PVC는 네임스페이스에 속한다*

**접근 모드**
| 모드 | 약어 | 의미 |
|---|---|---|
| ReadWriteOnce | RWO | **한 노드**에서 읽기·쓰기 |
| ReadOnlyMany | ROX | 여러 노드에서 읽기 |
| ReadWriteMany | RWX | 여러 노드에서 읽기·쓰기 |

> 접근 모드는 Pod 수가 아니라 **노드 수** 기준입니다.

### 5.3 PVC 만들기 (개발자)
```yaml
# Chapter06/mongodb-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc
spec:
  resources:
    requests:
      storage: 1Gi
  accessModes:
  - ReadWriteOnce
  storageClassName: ""     # 동적 프로비저닝 말고, 미리 만든 PV에 바인딩
```
```bash
kubectl get pvc     # STATUS: Bound, VOLUME: mongodb-pv
kubectl get pv      # STATUS: Bound, CLAIM: default/mongodb-pvc
```

### 5.4 Pod에서 PVC 사용
```yaml
# Chapter06/mongodb-pod-pvc.yaml (일부)
volumes:
- name: mongodb-data
  persistentVolumeClaim:
    claimName: mongodb-pvc
```

![그림 6.8](./images/fig06_08.png)
*📖 Kubernetes in Action 그림 6.8 (p.182) — GCE 디스크를 Pod에서 직접 쓰는 방식 vs PVC·PV를 거치는 방식: Pod 정의에서 인프라 정보가 사라진다*

### 5.5 PV 회수 정책 (Reclaim Policy)

![그림 6.9](./images/fig06_09.png)
*📖 Kubernetes in Action 그림 6.9 (p.184) — PV, PVC, Pod의 생명주기: 관리자가 PV 생성 → 사용자가 PVC로 바인딩 → Pod 사용 → PVC 삭제 → 회수*

| 정책 | PVC 삭제 시 |
|---|---|
| `Retain` | PV와 데이터 유지. 관리자가 수동 정리 (Released 상태, 다른 PVC에 자동 바인딩 안 됨) |
| `Delete` | PV와 실제 디스크도 삭제 (동적 프로비저닝 기본값) |
| `Recycle` | ⚠️ deprecated |

---

## 6. 동적 프로비저닝 (6.6절)
관리자가 PV를 **미리 하나하나 만들 필요 없이**, PVC가 생기면 **자동으로 PV(디스크)를 만들어** 줍니다.

### 6.1 StorageClass
```yaml
# Chapter06/storageclass-fast-gcepd.yaml (책) → 최신은 CSI provisioner 사용
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
provisioner: kubernetes.io/gce-pd      # 최신: pd.csi.storage.gke.io
parameters:
  type: pd-ssd
```
```yaml
# PVC에서 지정
spec:
  storageClassName: fast
```

![그림 6.10](./images/fig06_10.png)
*📖 Kubernetes in Action 그림 6.10 (p.190) — 동적 프로비저닝 전체 흐름: 관리자가 StorageClass와 프로비저너 설정 → 사용자가 PVC 생성 → 프로비저너가 실제 디스크와 PV를 만들고 바인딩 → Pod 사용*

### 6.2 기본 StorageClass
```bash
kubectl get sc
# NAME                 PROVISIONER             ...
# standard (default)   rancher.io/local-path   ← kind / minikube 기본
```
- PVC에 `storageClassName`을 **생략**하면 → 기본 StorageClass로 동적 프로비저닝.
- `storageClassName: ""` (빈 문자열) → 동적 프로비저닝 안 함, 미리 만든 PV에만 바인딩.

> 💡 결론: 개발자는 **PVC만** 쓰면 되고, PVC YAML은 어느 클러스터에서도 그대로 동작합니다.

---

## 7. 실습 (30분)

```bash
cd ../Chapter06          # education 폴더에서 시작

# 1) emptyDir: 두 컨테이너가 파일 공유
kubectl create -f fortune-pod.yaml
kubectl port-forward fortune 8080:80 &
curl localhost:8080; sleep 10; curl localhost:8080      # 10초마다 내용 바뀜
kubectl exec fortune -c web-server -- ls /usr/share/nginx/html

# 2) 동적 프로비저닝으로 MongoDB 데이터 유지
kubectl get sc                                          # 기본 StorageClass 확인
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc
spec:
  resources:
    requests:
      storage: 100Mi
  accessModes: [ReadWriteOnce]
EOF
kubectl get pvc                    # local-path는 Pod가 쓸 때 바인딩(WaitForFirstConsumer) → Pending이 정상
kubectl create -f mongodb-pod-pvc.yaml
kubectl get pvc,pv

# 3) 데이터 쓰기
kubectl exec -it mongodb -- mongo     # 최신 이미지면 mongosh
> use mystore
> db.foo.insert({name:'foo'})
> exit

# 4) Pod 삭제 후 다시 만들기 → 데이터 유지 확인
kubectl delete pod mongodb
kubectl create -f mongodb-pod-pvc.yaml
kubectl exec -it mongodb -- mongo --eval 'db.getSiblingDB("mystore").foo.find()'

# 5) 회수 정책 확인
kubectl get pv -o custom-columns=NAME:.metadata.name,RECLAIM:.spec.persistentVolumeReclaimPolicy
kubectl delete pod mongodb; kubectl delete pvc mongodb-pvc
kubectl get pv                     # Delete 정책이면 PV도 사라짐

kubectl delete pod fortune
```
> mongodb-pod-pvc.yaml의 이미지는 `mongo` (latest)입니다. 6.0 이후는 `mongo` 셸 대신 `mongosh`를 쓰므로, 실습이 막히면 `image: mongo:4.4`로 바꾸세요.

---

## 정리
- 컨테이너 파일시스템은 재시작 시 사라진다 → Volume.
- emptyDir: Pod 안 컨테이너 간 공유 / hostPath: 노드 파일 (일반 앱엔 X).
- **PV**(관리자, 클러스터 범위) ↔ **PVC**(개발자, 네임스페이스 범위) → Pod는 PVC만 참조.
- **StorageClass** + 동적 프로비저닝: PVC만 만들면 디스크가 자동 생성.
- 접근 모드는 노드 기준(RWO/ROX/RWX), 회수 정책은 Retain/Delete.

## 퀴즈
1. emptyDir의 데이터는 컨테이너가 재시작되면? Pod가 삭제되면?
2. hostPath를 데이터베이스 저장소로 쓰면 안 되는 이유는?
3. PV와 PVC를 나눈 목적은?
4. RWO 볼륨을 같은 노드의 Pod 두 개가 마운트할 수 있나?
5. PVC에서 storageClassName을 생략하면?

<details><summary>정답</summary>

1. 재시작: 유지된다. Pod 삭제: 사라진다.
2. Pod가 다른 노드로 옮겨지면 이전 노드의 데이터를 볼 수 없다.
3. 인프라(스토리지) 세부 사항을 개발자/Pod 정의에서 분리해 이식성을 높이기 위해.
4. 가능하다. RWO는 노드 단위의 제한이다. (Pod 하나로 제한하려면 최신 버전의 ReadWriteOncePod)
5. 기본 StorageClass로 동적 프로비저닝된다.
</details>

## 다음 시간 예고
앱 설정값과 비밀번호를 이미지에서 분리하는 **ConfigMap과 Secret**을 배웁니다.
