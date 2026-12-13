# Day 2. 컨트롤러: ReplicaSet · Deployment · DaemonSet · Job · CronJob

> 교재 범위: 4.2–4.4 (PDF p.17–24), Deployment (p.90–106)
> 예제: Dify `api`·`worker` Deployment, DB 마이그레이션 Job, 정리 CronJob, 로그 수집 DaemonSet / Archestra migration Job, pre-pull DaemonSet

## 학습 목표
1. ReplicaSet이 "원하는 Pod 수"를 유지하는 원리(셀렉터·복제본 수·템플릿)를 설명할 수 있다.
2. Deployment로 롤링 업데이트·롤백·일시정지를 수행할 수 있다.
3. 워크로드 성격에 맞게 Deployment / DaemonSet / Job / CronJob을 고를 수 있다.

## 시간표 (90분)

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | Day 1 복습 퀴즈 |
| 0:05–0:20 | ReplicaSet (RC와의 차이) |
| 0:20–0:45 | Deployment: 롤링 업데이트, maxSurge/maxUnavailable, 롤백 |
| 0:45–0:50 | 휴식 |
| 0:50–1:05 | DaemonSet, Job, CronJob |
| 1:05–1:25 | 실습: Dify api 배포 → 업데이트 → 실패 → 롤백 |
| 1:25–1:30 | 정리 |

---

## 1. 왜 컨트롤러가 필요한가?

Day 1에서 만든 `dify-api` Pod는 **노드가 죽으면 그냥 사라집니다.** 아무도 다시 만들어 주지 않습니다.
→ "항상 3개 유지해 줘"를 지켜 주는 존재가 **컨트롤러**입니다.

```
원하는 상태(spec.replicas: 3)  ←─ 비교 ─→  현재 상태(실행 중 Pod 2개)
                     └─ 차이 발견 → Pod 1개 생성   (Reconciliation Loop)
```

## 2. ReplicationController & ReplicaSet (교재 p.17–19)

### 구성요소 3가지
| 요소 | 의미 | Dify api 예 |
|---|---|---|
| Pod 셀렉터 | 관리 대상 Pod를 찾는 라벨 셀렉터 | `component=api` |
| 복제본 수 | 유지할 Pod 개수 | `3` |
| Pod 템플릿 | 새 Pod를 만들 때 쓰는 설계도 | `langgenius/dify-api` 컨테이너 |

![ReplicationController의 3요소: 셀렉터·복제본 수·템플릿](./images/p017.png)
*📖 교재 p.17 — ReplicationController의 3요소: 셀렉터·복제본 수·템플릿*

### RC vs RS
| | ReplicationController | ReplicaSet |
|---|---|---|
| 셀렉터 | 단일 라벨 일치만 | `matchLabels` + `matchExpressions`(In, NotIn, Exists, DoesNotExist) |
| 현재 | 사용하지 않음 (legacy) | Deployment가 **자동 생성**, 직접 만들 일은 거의 없음 |

### 노드 장애 시 동작 (p.18)
노드가 죽음 → 그 노드의 Pod가 사라짐 → RS가 "2개뿐" 감지 → 다른 노드에 새 Pod 생성.

![노드 장애 시 컨트롤러가 다른 노드에 Pod 재생성](./images/p018.png)
*📖 교재 p.18 — 노드 장애 시 컨트롤러가 다른 노드에 Pod 재생성*

### 팁
- `metadata.ownerReferences`로 Pod → RS → Deployment 상위 리소스를 추적할 수 있음.
- Pod를 남기고 RS만 삭제: `kubectl delete rs <name> --cascade=orphan` (교재의 `--cascade=false`는 구버전)
- **라벨을 바꿔 Pod를 RS에서 떼어내기**: 문제 있는 Pod를 디버깅용으로 격리할 때 유용
  ```bash
  kubectl -n dify label po <api-pod> component=api-debug --overwrite
  # RS는 api Pod가 하나 줄었다고 보고 새로 하나 만든다. 떼어낸 Pod는 그대로 남아 분석 가능
  ```

---

## 3. Deployment (교재 p.90–106)

### 3.1 업데이트 방식 비교 (p.91–94)

| 방식 | 설명 | 장단점 |
|---|---|---|
| Recreate | 기존 Pod 모두 삭제 → 새 Pod 생성 | 짧은 **다운타임** 발생. 두 버전 공존 불가한 경우에 사용 |
| Blue-Green | 새 버전 전체를 띄우고 Service 셀렉터를 한 번에 전환 | 리소스 2배 필요 |
| Rolling Update | 새 Pod를 조금씩 늘리고 기존 Pod를 조금씩 줄임 | **기본값**. 두 버전이 잠시 공존 → **DB 스키마 호환성** 주의 |

![Recreate: 모두 삭제 후 재생성 (다운타임 발생)](./images/p092.png)
*📖 교재 p.92 — Recreate: 모두 삭제 후 재생성 (다운타임 발생)*

![Blue-Green: Service 셀렉터를 한 번에 전환](./images/p093.png)
*📖 교재 p.93 — Blue-Green: Service 셀렉터를 한 번에 전환*

![롤링 업데이트: 조금씩 교체](./images/p094.png)
*📖 교재 p.94 — 롤링 업데이트: 조금씩 교체*

> Dify 사례: api 새 버전이 DB 스키마를 바꾼다면, 롤링 업데이트 중 **구버전 api도 새 스키마로 동작**할 수 있어야 합니다. 그래서 Dify는 마이그레이션을 별도 단계(Job)로 먼저 실행합니다. (아래 5절)

### 3.2 Deployment의 구조 (p.99)

```
Deployment (dify-api)
  └─ ReplicaSet (dify-api-7c9f8d6b5)      ← 이름 = Deployment명-템플릿해시
       ├─ Pod (dify-api-7c9f8d6b5-x2k4p)   ← 이름 = RS명-랜덤
       ├─ Pod (dify-api-7c9f8d6b5-9hq7m)
       └─ Pod (dify-api-7c9f8d6b5-lw3zn)
```
업데이트하면 **새 RS가 생기고**, 구 RS는 replicas 0으로 남아 **롤백용 이력**이 됩니다.

![Deployment → ReplicaSet → Pods](./images/p099.png)
*📖 교재 p.99 — Deployment → ReplicaSet → Pods*

![구 ReplicaSet이 리비전 이력(롤백용)으로 남음](./images/p101.png)
*📖 교재 p.101 — 구 ReplicaSet이 리비전 이력(롤백용)으로 남음*

### 예제 2-1. Dify api Deployment

```yaml
# dify-api-deploy.yaml
apiVersion: apps/v1                 # 교재의 apps/v1beta1 은 제거됨
kind: Deployment
metadata:
  name: dify-api
  namespace: dify
  labels: { app: dify, component: api }
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels: { app: dify, component: api }
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # 원하는 수(3)보다 최대 1개 더 (=4개까지)
      maxUnavailable: 0    # 업데이트 중에도 항상 3개는 Ready
  minReadySeconds: 10
  progressDeadlineSeconds: 600
  template:
    metadata:
      labels: { app: dify, component: api }
    spec:
      containers:
        - name: api
          image: langgenius/dify-api:1.4.0
          env:
            - { name: MODE, value: api }
            - { name: MIGRATION_ENABLED, value: "false" }   # 마이그레이션은 Job이 담당
          ports:
            - containerPort: 5001
          readinessProbe:
            httpGet: { path: /health, port: 5001 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /health, port: 5001 }
            initialDelaySeconds: 30
```

### 예제 2-2. Dify worker Deployment – 같은 이미지, 다른 역할

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dify-worker
  namespace: dify
spec:
  replicas: 2
  selector:
    matchLabels: { app: dify, component: worker }
  template:
    metadata:
      labels: { app: dify, component: worker }
    spec:
      terminationGracePeriodSeconds: 120    # 실행 중인 인덱싱 작업 마무리 시간
      containers:
        - name: worker
          image: langgenius/dify-api:1.4.0  # api와 동일 이미지
          env:
            - { name: MODE, value: worker } # Celery worker로 기동
```

> 같은 이미지를 `MODE` 환경변수로 역할만 바꿔 **별도 Deployment**로 운영 → 독립 스케일 가능.
> Archestra도 동일 패턴: 같은 `archestra/platform` 이미지를 `ARCHESTRA_PROCESS_TYPE=web | worker`로 나눠 `archestra-platform`, `archestra-worker` Deployment로 운영.

### 3.3 롤아웃 속도 제어: maxSurge / maxUnavailable (p.102–103)

replicas=3일 때:

| 설정 | 동작 | 언제? |
|---|---|---|
| surge=1, unavailable=0 | 4개까지 늘렸다가 1개씩 교체. 항상 3개 Ready | 트래픽 민감한 Dify api |
| surge=1, unavailable=1 | 최소 2개 유지하며 더 빠르게 교체 | 개발 환경 |
| surge=0, unavailable=1 | 추가 리소스 없이 교체 | 리소스 빠듯한 클러스터 |

![maxSurge / maxUnavailable에 따른 롤아웃 과정](./images/p103.png)
*📖 교재 p.103 — maxSurge / maxUnavailable에 따른 롤아웃 과정*

### 3.4 주요 명령 (p.100–106)

```bash
kubectl apply -f dify-api-deploy.yaml
kubectl -n dify rollout status deploy/dify-api

# 이미지 변경 → 롤링 업데이트 시작
kubectl -n dify set image deploy/dify-api api=langgenius/dify-api:1.5.0
kubectl -n dify annotate deploy/dify-api kubernetes.io/change-cause="upgrade to 1.5.0"   # --record 대체

kubectl -n dify rollout history deploy/dify-api
kubectl -n dify rollout undo deploy/dify-api                 # 직전 버전으로
kubectl -n dify rollout undo deploy/dify-api --to-revision=1

kubectl -n dify rollout pause deploy/dify-api                # 카나리처럼 일부만 바뀐 상태로 멈춤
kubectl -n dify rollout resume deploy/dify-api
kubectl -n dify rollout restart deploy/dify-api              # 설정만 바꾸고 Pod 재생성

kubectl -n dify scale deploy/dify-worker --replicas=5
```

### 3.5 잘못된 배포 막기 (p.105–106)
- **Readiness Probe**가 실패하는 새 Pod는 Ready가 되지 않음 → `maxUnavailable: 0`이면 기존 Pod가 삭제되지 않아 **장애가 퍼지지 않음.**
- `minReadySeconds`: 새 Pod가 Ready 후 이 시간 동안 안정적이어야 "사용 가능"으로 인정.
- `progressDeadlineSeconds`(기본 600초): 이 시간 안에 진행이 없으면 `ProgressDeadlineExceeded`로 실패 표시 → `rollout undo`.

![Readiness 실패로 잘못된 v3 롤아웃이 멈춤](./images/p105.png)
*📖 교재 p.105 — Readiness 실패로 잘못된 v3 롤아웃이 멈춤*

---

## 4. DaemonSet (교재 p.20–22)

**모든 노드(또는 특정 노드)마다 Pod 1개씩**. 노드가 추가되면 자동으로 따라 붙음.

![DaemonSet(노드마다 1개) vs ReplicaSet(임의 분산)](./images/p021.png)
*📖 교재 p.21 — DaemonSet(노드마다 1개) vs ReplicaSet(임의 분산)*

| 실제 예 | 이유 |
|---|---|
| 로그 수집기 (fluent-bit) – Dify api/worker 로그 수집 | 각 노드의 `/var/log/containers`를 읽어야 함 |
| 노드 모니터링 (node-exporter) | 노드별 메트릭 |
| CNI, kube-proxy | 노드 네트워크 구성 |
| **Archestra MCP 이미지 pre-pull** | 모든 노드에 MCP 서버 이미지를 미리 받아 두어, MCP Pod가 빠르게 시작되게 함 (`ARCHESTRA_ORCHESTRATOR_MCP_IMAGE_PREPULL_ENABLED`) |

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-collector
  namespace: kube-system
spec:
  selector:
    matchLabels: { app: log-collector }
  template:
    metadata:
      labels: { app: log-collector }
    spec:
      nodeSelector:
        workload: ai-apps              # 이 라벨이 있는 노드에만 (p.22)
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:3.0
          volumeMounts:
            - { name: varlog, mountPath: /var/log, readOnly: true }
      volumes:
        - name: varlog
          hostPath: { path: /var/log }
```
- 교재 포인트: 노드 라벨을 지우면 그 노드의 DaemonSet Pod는 삭제된다. Taint가 있는 노드는 해당 toleration이 있어야 배치됨(시스템 DaemonSet들은 대개 toleration을 가짐).

![nodeSelector로 특정 노드에만 DaemonSet 배포](./images/p022.png)
*📖 교재 p.22 — nodeSelector로 특정 노드에만 DaemonSet 배포*

---

## 5. Job (교재 p.23–24)

**한 번 실행하고 끝나는 작업.** 성공하면 재시작하지 않고, 실패할 때만 재시도.

### 예제 2-3. Dify DB 마이그레이션 Job (배포 전 실행)

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: dify-db-migrate-1-5-0
  namespace: dify
spec:
  backoffLimit: 3                  # 실패 시 재시도 횟수
  activeDeadlineSeconds: 600       # 10분 넘으면 실패 처리
  ttlSecondsAfterFinished: 3600    # 완료 1시간 후 자동 정리
  template:
    spec:
      restartPolicy: OnFailure     # Job은 Never 또는 OnFailure만 허용
      containers:
        - name: migrate
          image: langgenius/dify-api:1.5.0
          command: ["flask", "db", "upgrade"]
          # DB 접속 정보는 Day 5에서 Secret으로 주입
```

- Archestra Helm 차트도 같은 패턴: `migration-job.yaml` (값 `archestra.migrationJob.enabled`).
- 배포 순서: **Job(마이그레이션) 완료 → Deployment 이미지 업데이트**. Helm에선 `pre-upgrade` hook으로 자동화.

### 병렬 Job: completions / parallelism
```yaml
spec:
  completions: 10    # 총 10번 성공해야 완료
  parallelism: 3     # 동시에 3개씩
```
→ 예: Dify 지식베이스 문서 10개 묶음을 3개씩 병렬 재인덱싱.

## 6. CronJob (교재 p.24)

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: dify-postgres-backup
  namespace: dify
spec:
  schedule: "0 3 * * *"              # 분 시 일 월 요일 → 매일 03:00
  timeZone: "Asia/Seoul"
  concurrencyPolicy: Forbid           # 이전 실행이 안 끝났으면 건너뜀
  startingDeadlineSeconds: 300        # 5분 안에 시작 못하면 이번 회차 포기
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: backup
              image: postgres:15-alpine
              command: ["sh", "-c", "pg_dump -h dify-postgres -U postgres dify > /backup/dify-$(date +%F).sql"]
```

> 💬 토론: Dify는 주기 작업을 Celery Beat(`MODE=beat`, 상시 실행 Deployment 1개)로 처리합니다. CronJob과 비교하면?
> - Celery Beat: 앱 내부 스케줄, 짧은 주기에 유리, 단 **replicas는 반드시 1**(중복 실행 방지)
> - CronJob: 쿠버네티스가 스케줄, 실행할 때만 리소스 사용, 이력·실패 관리가 표준화됨

---

## 7. 워크로드 선택 가이드

| 질문 | 선택 |
|---|---|
| 계속 떠 있고, 몇 개든 똑같은 복제본이면 된다 | **Deployment** (Dify api/worker/web, Archestra platform) |
| 모든 노드마다 1개씩 | **DaemonSet** |
| 한 번 실행 후 종료 | **Job** (마이그레이션) |
| 주기적으로 실행 후 종료 | **CronJob** (백업, 정리) |
| 각 Pod가 고유 ID와 전용 디스크를 가져야 한다 | **StatefulSet** (Day 4: PostgreSQL, Weaviate) |

---

## 8. 실습 (20분)

> 실제 Dify 이미지는 DB가 없으면 기동하지 않으므로, 롤링 업데이트 실습은 `nginx` 이미지로 **Dify api 역할을 대신**합니다.

```bash
# 1) "dify-api" 대역 Deployment 생성
kubectl -n dify create deployment dify-api --image=nginx:1.25 --replicas=3
kubectl -n dify get deploy,rs,po -l app=dify-api

# 2) 자가 치유: Pod 하나 삭제 → 즉시 새로 생성되는지
kubectl -n dify delete po -l app=dify-api --wait=false | head -1
kubectl -n dify get po -l app=dify-api -w

# 3) 롤링 업데이트 관찰 (다른 터미널에서 -w)
kubectl -n dify set image deploy/dify-api nginx=nginx:1.27
kubectl -n dify rollout status deploy/dify-api
kubectl -n dify get rs        # RS 2개(구/신) 확인

# 4) 잘못된 이미지로 배포 → 멈춤 확인 → 롤백
kubectl -n dify set image deploy/dify-api nginx=nginx:does-not-exist
kubectl -n dify get po        # ImagePullBackOff, 그러나 기존 Pod는 살아 있음
kubectl -n dify rollout undo deploy/dify-api
kubectl -n dify rollout history deploy/dify-api

# 5) Job
kubectl -n dify create job migrate-demo --image=busybox -- sh -c "echo migrating...; sleep 5; echo done"
kubectl -n dify get job,po -l job-name=migrate-demo
kubectl -n dify logs job/migrate-demo

# 6) CronJob (매 분)
kubectl -n dify create cronjob cleanup-demo --image=busybox --schedule="*/1 * * * *" -- echo cleanup
kubectl -n dify get cronjob,job -w
```

---

## 정리
- 컨트롤러는 원하는 상태와 현재 상태를 계속 비교해 맞춘다 (Reconciliation).
- Deployment → ReplicaSet → Pod. 업데이트마다 새 RS, 구 RS는 롤백 이력.
- `maxUnavailable: 0` + Readiness Probe = 잘못된 배포가 서비스 장애로 번지지 않게 하는 안전장치.
- 같은 이미지라도 역할이 다르면 별도 Deployment (Dify api/worker, Archestra web/worker).
- 마이그레이션은 Job, 백업은 CronJob, 노드별 에이전트는 DaemonSet.

## 퀴즈
1. replicas=4, maxSurge=25%, maxUnavailable=25%이면 업데이트 중 Pod 수의 최소/최대는?
2. Dify `beat`(Celery Beat)를 replicas: 3으로 두면 어떤 문제가?
3. Job의 `restartPolicy`에 `Always`를 쓸 수 없는 이유는?
4. 새 이미지가 기동은 되지만 `/health`가 500을 반환한다. `maxUnavailable: 0`이면 서비스는?

<details><summary>정답</summary>

1. 최소 3, 최대 5.
2. 스케줄 작업이 3번씩 중복 실행된다.
3. Job은 "완료"가 목적인데 Always면 성공해도 계속 재시작되기 때문.
4. 새 Pod가 Ready가 되지 않아 롤아웃이 멈추고, 기존 Pod 3개가 계속 서비스한다.
</details>

## 다음 시간 예고
Pod IP는 재생성될 때마다 바뀝니다. Dify `api`가 `sandbox`를 어떻게 항상 찾아갈까요? → **Service, DNS, Ingress**
