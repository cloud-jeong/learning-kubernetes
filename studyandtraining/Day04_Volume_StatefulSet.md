# Day 4. Volume · PV/PVC · StorageClass · StatefulSet

> 교재 범위: 3장 Volume (PDF p.53–68), StatefulSet (p.107–117)
> 예제: Dify 업로드 파일 저장소, PostgreSQL·Weaviate StatefulSet, nginx↔api 공유 볼륨 / Archestra 번들 PostgreSQL PVC, file-storage PVC

## 학습 목표
1. 컨테이너 파일시스템이 왜 휘발성인지, 볼륨으로 무엇을 해결하는지 설명할 수 있다.
2. emptyDir / hostPath / PVC를 용도에 맞게 고를 수 있다.
3. PV·PVC·StorageClass의 관계와 동적 프로비저닝을 설명할 수 있다.
4. Deployment 대신 StatefulSet이 필요한 이유(고정 ID, 전용 스토리지)를 설명할 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 3 복습 |
| 0:05–0:20 | 볼륨 소개, emptyDir, hostPath |
| 0:20–0:45 | PV / PVC / StorageClass, 동적 프로비저닝, 확장 |
| 0:45–0:50 | 휴식 |
| 0:50–1:10 | StatefulSet: 고정 이름, volumeClaimTemplates, 노드 장애 |
| 1:10–1:25 | 실습: Dify PostgreSQL StatefulSet 데이터 유지 확인 |
| 1:25–1:30 | 정리 |

---

## 1. 볼륨 소개 (교재 p.53)

- 컨테이너가 재시작되면 **컨테이너 파일시스템의 변경 내용은 사라진다.**
- 볼륨은 **Pod 스펙에 정의**되고, Pod 안 여러 컨테이너가 **공유**할 수 있다.

| 볼륨 유형 | 수명 | 실제 예 |
|---|---|---|
| `emptyDir` | Pod와 같음 | 컨테이너 간 임시 파일 공유, 캐시 |
| `hostPath` | 노드와 같음 | 로그 수집 DaemonSet이 `/var/log` 읽기 |
| `configMap` / `secret` | 리소스와 같음 | 설정 파일, 인증서 (Day 5) |
| `persistentVolumeClaim` | **Pod와 무관(영구)** | DB 데이터, 업로드 파일 |
| ~~`gitRepo`~~ | deprecated | → initContainer로 `git clone` 후 emptyDir 공유 |

![gitRepo 볼륨 (deprecated – 지금은 initContainer로 대체)](./images/p056.png)
*📖 교재 p.56 — gitRepo 볼륨 (deprecated – 지금은 initContainer로 대체)*

---

## 2. emptyDir – 컨테이너 사이 데이터 공유 (교재 p.54–55)

- Pod 생성 시 빈 디렉터리로 생성, **Pod 삭제 시 함께 삭제**.
- 컨테이너가 재시작돼도 Pod가 살아 있으면 **데이터 유지** (수명 단위가 Pod).
- `medium: Memory` → RAM 기반 tmpfs (빠르지만 메모리 limit에 포함).

### 예제 4-1. Dify sandbox 의존성 캐시를 initContainer와 공유
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sandbox-with-deps
  namespace: dify
spec:
  initContainers:
    - name: prepare-deps            # 메인 컨테이너보다 먼저 실행 후 종료
      image: python:3.12-slim
      command: ["sh", "-c", "pip download -d /deps requests numpy"]
      volumeMounts:
        - { name: deps, mountPath: /deps }
  containers:
    - name: sandbox
      image: langgenius/dify-sandbox:0.2.12
      volumeMounts:
        - { name: deps, mountPath: /dependencies, readOnly: true }
        - { name: tmp,  mountPath: /tmp }
  volumes:
    - name: deps
      emptyDir: {}
    - name: tmp
      emptyDir:
        medium: Memory
        sizeLimit: 256Mi
```
> 실제 Archestra도 MCP 서버 Pod에 `ARCHESTRA_ORCHESTRATOR_MCP_SERVER_EPHEMERAL_STORAGE_REQUEST/LIMIT`(기본 256Mi/1Gi)로 임시 저장소 사용량을 제한합니다. emptyDir과 컨테이너 쓰기 레이어가 여기에 포함됩니다.

## 3. hostPath – 노드 파일시스템 접근 (교재 p.57–58)

![hostPath: 노드 파일시스템을 Pod에 마운트](./images/p057.png)
*📖 교재 p.57 — hostPath: 노드 파일시스템을 Pod에 마운트*

- 노드의 디렉터리를 Pod에 마운트. **주로 DaemonSet**(로그·모니터링 에이전트)이 사용.
- ⚠️ **DB 데이터 저장에 쓰면 안 되는 이유**: Pod가 다른 노드로 재스케줄되면 데이터가 없다. 노드 고정(nodeSelector)으로 피해도 **노드 장애 시 데이터 접근 불가**.
- ⚠️ 보안: `/`나 `/var/run` 등을 마운트하면 노드 탈취 위험 → Day 6 Pod Security에서 제한.

---

## 4. PersistentVolume & PersistentVolumeClaim (교재 p.59–63)

### 4.1 왜 둘로 나눴나?
- **인프라 담당**: 실제 디스크(NFS, EBS, Ceph...)를 준비하고 PV로 등록
- **개발자**: "20Gi, RWO 디스크 주세요"라고 **PVC로 요청**만 함 → 스토리지 세부사항을 몰라도 됨

![PV(관리자) ↔ PVC(개발자) ↔ Pod](./images/p059.png)
*📖 교재 p.59 — PV(관리자) ↔ PVC(개발자) ↔ Pod*

```
 Pod ──(volumes.persistentVolumeClaim)──▶ PVC "dify-storage" ──(Bound)──▶ PV ──▶ 실제 디스크(NFS/EBS…)
```

### 4.2 PV 주요 옵션 (p.60)

| 옵션 | 값 | 설명 |
|---|---|---|
| capacity | `100Gi` | 용량 |
| volumeMode | `Filesystem`(기본) / `Block` | |
| accessModes | **RWO** ReadWriteOnce | 한 **노드**에서 읽기/쓰기 (EBS, 일반 블록 디스크) |
| | **ROX** ReadOnlyMany | 여러 노드 읽기 전용 |
| | **RWX** ReadWriteMany | 여러 노드 읽기/쓰기 (NFS, EFS, Azure File) |
| | RWOP ReadWriteOncePod | 한 Pod만 (최신 추가) |
| reclaimPolicy | `Retain` | PVC 삭제 후에도 데이터 보존 (수동 정리) |
| | `Delete` | PVC 삭제 시 디스크도 삭제 (클라우드 동적 디스크 기본값) |
| | ~~`Recycle`~~ | deprecated |

### 4.3 Access Mode가 아키텍처를 결정한다 – Dify 업로드 파일 사례

Dify `api`와 `worker`는 둘 다 업로드 파일(지식베이스 원본 문서)에 접근해야 합니다.

| 선택지 | 설정 | 결과 |
|---|---|---|
| A. RWO 디스크 | `STORAGE_TYPE=opendal`, `OPENDAL_SCHEME=fs` + RWO PVC | api 3개, worker 2개가 **서로 다른 노드면 마운트 불가** ❌ |
| B. RWX 공유 스토리지 | NFS/EFS 기반 RWX PVC | 여러 Pod 공유 가능 ✅ (NFS 성능/락 주의) |
| C. 오브젝트 스토리지 | `STORAGE_TYPE=s3` (S3, MinIO, Azure Blob…) | 볼륨 불필요, **가장 권장** ✅ |

> 교훈: "수평 확장하는 무상태 Deployment"는 로컬 디스크에 상태를 두지 말 것. 파일은 오브젝트 스토리지, 상태는 DB로.

### 4.4 PV 라이프사이클 (p.61)
```
Available ──(PVC 바인딩)──▶ Bound ──(PVC 삭제)──▶ Released ──(Retain: 수동 정리 / Delete: 자동 삭제)
```
Released 상태의 PV는 데이터가 남아 있어 **자동으로 다른 PVC에 다시 붙지 않습니다**(데이터 유출 방지).

![PV 라이프사이클과 네임스페이스별 PVC](./images/p061.png)
*📖 교재 p.61 — PV 라이프사이클과 네임스페이스별 PVC*

### 예제 4-2. 정적 프로비저닝 – NFS PV + PVC (교재 p.60–63)
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: dify-shared-nfs
  labels: { purpose: dify-storage }
spec:
  capacity: { storage: 100Gi }
  accessModes: [ReadWriteMany]
  persistentVolumeReclaimPolicy: Retain
  nfs:
    server: 192.168.10.50
    path: /exports/dify
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dify-storage
  namespace: dify
spec:
  accessModes: [ReadWriteMany]
  storageClassName: ""            # 동적 프로비저너가 끼어들지 않도록 (p.68)
  resources:
    requests: { storage: 50Gi }
  selector:
    matchLabels: { purpose: dify-storage }
```
Pod에서 사용:
```yaml
volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: dify-storage
containers:
  - name: api
    volumeMounts:
      - { name: storage, mountPath: /app/api/storage }
```

---

## 5. 동적 프로비저닝 & StorageClass (교재 p.64–67)

- 관리자가 PV를 미리 만들 필요 없이, **PVC만 만들면 StorageClass의 프로비저너가 디스크와 PV를 자동 생성.**
- `storageClassName`을 생략하면 **default StorageClass** 사용.

![StorageClass를 통한 동적 프로비저닝](./images/p064.png)
*📖 교재 p.64 — StorageClass를 통한 동적 프로비저닝*

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com           # 교재의 kubernetes.io/azure-file 등 in-tree는 CSI로 이전
parameters:
  type: gp3
reclaimPolicy: Delete
allowVolumeExpansion: true             # PVC 확장 허용 (p.67)
volumeBindingMode: WaitForFirstConsumer # Pod가 스케줄된 노드의 AZ에 디스크 생성
```

```bash
kubectl get storageclass          # (default) 표시 확인
# PVC 확장: spec.resources.requests.storage 값만 올리면 됨 (축소는 불가)
kubectl -n dify patch pvc data-dify-postgres-0 -p '{"spec":{"resources":{"requests":{"storage":"50Gi"}}}}'
```

> `WaitForFirstConsumer`가 중요한 이유: `Immediate`면 디스크가 a존에 먼저 생기고, Pod가 b존 노드에 배치되면 **마운트 불가**.

---

## 6. StatefulSet (교재 p.107–117)

### 6.1 Deployment로 DB를 띄우면 생기는 문제 (p.107–108)
- Pod 템플릿의 PVC는 **모든 복제본이 같은 PVC를 공유** → PostgreSQL 3개가 한 디스크에? ❌
- Pod 이름이 랜덤(`dify-postgres-7c9f-x2k4p`) → "누가 primary인지" 식별 불가.
- 복제본마다 RS를 따로 만들면? → 스케일할 때마다 RS·Service를 수동 추가 ❌

![Deployment로 상태 저장 앱을 복제할 때의 문제들](./images/p107.png)
*📖 교재 p.107 — Deployment로 상태 저장 앱을 복제할 때의 문제들*

![Pod마다 Service·RS를 따로 두는 번거로운 방식](./images/p108.png)
*📖 교재 p.108 — Pod마다 Service·RS를 따로 두는 번거로운 방식*

### 6.2 StatefulSet이 보장하는 것 (p.109–111)

| | Deployment | StatefulSet |
|---|---|---|
| Pod 이름 | 랜덤 해시 | **순서 번호**: `postgres-0`, `postgres-1` |
| 재생성 시 | 새 이름·새 IP | **같은 이름**, 같은 DNS, **같은 PVC**에 재연결 |
| 스토리지 | 공유 PVC | `volumeClaimTemplates`로 **Pod마다 전용 PVC** |
| 생성/삭제 순서 | 동시 | 0→1→2 생성, 2→1→0 삭제 (한 번에 하나씩) |
| 네트워크 ID | – | Headless Service로 `postgres-0.postgres-headless.dify.svc` |

![StatefulSet: 예측 가능한 이름, 가장 높은 번호부터 축소](./images/p109.png)
*📖 교재 p.109 — StatefulSet: 예측 가능한 이름, 가장 높은 번호부터 축소*

![노드 장애 시 StatefulSet은 같은 이름으로 재생성](./images/p110.png)
*📖 교재 p.110 — 노드 장애 시 StatefulSet은 같은 이름으로 재생성*

![volumeClaimTemplates: Pod마다 전용 PVC, 축소해도 PVC 유지](./images/p111.png)
*📖 교재 p.111 — volumeClaimTemplates: Pod마다 전용 PVC, 축소해도 PVC 유지*

### 예제 4-3. Dify PostgreSQL StatefulSet

```yaml
apiVersion: v1
kind: Service
metadata:
  name: dify-postgres-headless
  namespace: dify
spec:
  clusterIP: None
  selector: { app: dify, component: postgres }
  ports: [ { port: 5432 } ]
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: dify-postgres
  namespace: dify
spec:
  serviceName: dify-postgres-headless     # Pod별 DNS를 만들어 줄 Headless Service
  replicas: 1
  selector:
    matchLabels: { app: dify, component: postgres }
  template:
    metadata:
      labels: { app: dify, component: postgres }
    spec:
      containers:
        - name: postgres
          image: postgres:15-alpine
          env:
            - { name: POSTGRES_DB, value: dify }
            - { name: POSTGRES_PASSWORD, value: difyai123456 }   # Day 5에서 Secret으로
            - { name: PGDATA, value: /var/lib/postgresql/data/pgdata }
          ports: [ { containerPort: 5432 } ]
          readinessProbe:
            exec: { command: ["pg_isready", "-U", "postgres"] }
            periodSeconds: 5
          volumeMounts:
            - { name: data, mountPath: /var/lib/postgresql/data }
  volumeClaimTemplates:                    # Pod마다 PVC 자동 생성: data-dify-postgres-0
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests: { storage: 20Gi }
```

### 실제 사례로 보는 StatefulSet
| 워크로드 | 왜 StatefulSet? |
|---|---|
| Dify PostgreSQL / Redis | 데이터 영속성, 고정 엔드포인트 |
| **Dify Weaviate** (벡터 DB) | 각 노드가 서로 다른 샤드를 가짐 → `weaviate-0`, `weaviate-1`이 **각자 자기 디스크**를 유지해야 함. Headless Service로 서로를 찾음(gossip) |
| **Archestra 번들 PostgreSQL** | PVC 이름이 `data-archestra-platform-postgresql-0` → StatefulSet의 `volumeClaimTemplates` 이름 규칙(`<템플릿명>-<STS명>-<번호>`) 그대로 |

### PVC는 StatefulSet을 지워도 남는다
- 스케일 다운/삭제 시 **PVC는 자동 삭제되지 않음** (데이터 보호). (`persistentVolumeClaimRetentionPolicy`로 변경 가능)
- Archestra 문서: `helm uninstall` 해도 DB 디스크는 남으므로 완전 초기화하려면
  ```bash
  kubectl delete pvc data-archestra-platform-postgresql-0 --namespace archestra
  ```

### 6.3 노드 장애 시 StatefulSet (교재 p.116–117)

![다른 노드로 옮겨져도 같은 이름·같은 스토리지](./images/p115.png)
*📖 교재 p.115 — 다른 노드로 옮겨져도 같은 이름·같은 스토리지*
- 노드가 `NotReady`가 되면 그 위의 `postgres-0`은 `Unknown`/`Terminating` 상태로 남는다.
- StatefulSet은 **"같은 이름의 Pod가 동시에 2개 존재"하는 것을 절대 허용하지 않음** → 기존 Pod가 확실히 죽었는지 모르면 새로 만들지 않는다. (두 Pod가 같은 디스크에 쓰면 데이터 손상!)
- 관리자가 노드가 진짜 죽었음을 확인한 뒤 강제 삭제:
  ```bash
  kubectl -n dify delete po dify-postgres-0 --force --grace-period=0
  ```
  ⚠️ 노드가 살아 있는데 네트워크만 끊긴 경우 강제 삭제는 **split-brain** 위험.

> 운영 권장: 직접 DB StatefulSet을 관리하기보다 관리형 DB(RDS, Cloud SQL) 또는 Operator(CloudNativePG 등) 사용. Archestra 문서도 운영 환경에서 관리형 PostgreSQL(15+, pgvector 확장)을 권장합니다.

---

## 7. 실습 (15분)

```bash
# 1) StorageClass 확인 (kind는 local-path가 default)
kubectl get sc

# 2) 예제 4-3 적용
kubectl apply -f dify-postgres-sts.yaml
kubectl -n dify get sts,po,pvc -l component=postgres

# 3) 데이터 쓰기
kubectl -n dify exec -it dify-postgres-0 -- psql -U postgres -d dify -c \
  "CREATE TABLE apps(name text); INSERT INTO apps VALUES ('my-chatbot');"

# 4) Pod 삭제 → 같은 이름으로 재생성 → 데이터 유지 확인
kubectl -n dify delete po dify-postgres-0
kubectl -n dify get po -w                      # dify-postgres-0 다시 생성
kubectl -n dify exec -it dify-postgres-0 -- psql -U postgres -d dify -c "SELECT * FROM apps;"

# 5) Pod별 고정 DNS 확인
kubectl -n dify run dns --rm -it --image=busybox:1.36 -- nslookup dify-postgres-0.dify-postgres-headless

# 6) emptyDir과 비교: Deployment에 emptyDir 마운트 → 파일 작성 → Pod 삭제 → 사라짐 확인
```

---

## 정리
- 컨테이너 파일시스템은 휘발성. emptyDir은 Pod 수명, PVC는 영구.
- PV(인프라) ↔ PVC(요청) 분리, StorageClass로 동적 생성. 클라우드에선 `WaitForFirstConsumer`.
- RWO 디스크는 여러 노드의 Pod가 공유 불가 → 수평 확장 앱의 파일은 오브젝트 스토리지(Dify `STORAGE_TYPE=s3`).
- StatefulSet = 고정 이름 + 고정 DNS + Pod별 전용 PVC + 순서 보장. DB·벡터 DB에 사용.
- StatefulSet은 안전을 위해 노드 장애 시 자동으로 대체 Pod를 만들지 않는다.

## 퀴즈
1. Dify api를 replicas 3으로 늘렸더니 일부 Pod가 `Multi-Attach error`로 ContainerCreating에 머문다. 원인과 해결책은?
2. `helm uninstall` 후 Archestra를 다시 설치했더니 이전 관리자 계정이 그대로 있다. 왜?
3. Weaviate를 Deployment로 3개 띄우면 안 되는 이유는?
4. reclaimPolicy `Delete`인 PVC를 실수로 삭제하면?

<details><summary>정답</summary>

1. RWO PVC를 여러 노드의 Pod가 마운트하려 함. RWX 스토리지 또는 S3 같은 오브젝트 스토리지로 변경.
2. StatefulSet PVC(`data-archestra-platform-postgresql-0`)가 삭제되지 않고 남아 다시 바인딩되었기 때문.
3. 각 노드가 고유한 샤드 데이터를 가지므로 Pod별 전용 디스크와 고정 ID가 필요.
4. PV와 실제 디스크까지 삭제되어 데이터 유실. 중요 데이터는 `Retain` + 백업(CronJob, Day 2).
</details>

## 다음 시간 예고
지금까지 `POSTGRES_PASSWORD`를 YAML에 평문으로 썼습니다. → **ConfigMap, Secret**으로 분리하고, Archestra가 MCP Pod를 만들 수 있는 **권한(RBAC)** 을 설계합니다.
