# Kubernetes Internal 입문 과정 (7일 × 90분)

> 원본 교재: `Kubernetes Internal_revised.pdf` ("Kubernetes in Action" 기반, 192p)
> 대상: Kubernetes 초보 (Docker 컨테이너를 실행해 본 정도)
> 예제 테마: **Dify**(LLM 앱 개발 플랫폼)와 **Archestra**(MCP/AI 에이전트 플랫폼)의 실제 워크로드

---

## 왜 Dify / Archestra 인가?

두 플랫폼에는 Kubernetes의 거의 모든 워크로드 종류가 들어 있어서, 교재 개념을 "실제 서비스에서는 이렇게 쓴다"로 바로 연결할 수 있습니다.

| Kubernetes 개념 | Dify에서의 예 | Archestra에서의 예 |
|---|---|---|
| Deployment (무상태) | `api`, `worker`, `web`, `sandbox`, `plugin-daemon`, `nginx` | `archestra-platform`(web), `archestra-worker` |
| StatefulSet (상태 유지) | PostgreSQL, Redis, Weaviate(벡터 DB) | 번들 PostgreSQL (`archestra-platform-postgresql-0`) |
| Job | DB 마이그레이션 (`flask db upgrade`) | `migration-job` |
| CronJob | 오래된 로그/데이터 정리 작업 (`worker_beat` 대체 예) | – (예시로 DB 백업) |
| DaemonSet | 노드별 로그 수집기(fluent-bit) | MCP 서버 이미지 pre-pull DaemonSet |
| Service / Ingress | `/api`, `/console/api` → api, `/` → web | 단일 포트 3000 (UI + API + MCP Gateway) |
| ConfigMap / Secret | `SECRET_KEY`, `DB_PASSWORD`, `nginx.conf` | `<release>-auth` Secret, `ARCHESTRA_DATABASE_URL` |
| ServiceAccount / RBAC | (일반 앱: 기본 SA) | 플랫폼이 **MCP 서버 Pod를 직접 생성** → Pod 생성 권한 필요 |
| Probe | `api` `/health`, Weaviate `/v1/.well-known/ready` | `/ready` (준비 전·종료 중 503) |
| HPA / PDB | `api`, `worker` 수평 확장 | Helm에 HPA·PDB 템플릿 포함 |
| NetworkPolicy | `sandbox`는 외부 직접 접근 차단, `ssrf_proxy`만 통과 | MCP Pod 송신(egress) 제한 |

---

## 일정표

| Day | 주제 | 교재 범위 (PDF 쪽) | 핵심 실습 |
|---|---|---|---|
| [Day 1](./Day01_Pod_기초.md) | 쿠버네티스 첫걸음 & Pod | 1장 (p.2–16) | Dify `sandbox` Pod 띄우기, 라벨/네임스페이스 |
| [Day 2](./Day02_컨트롤러_Deployment.md) | 컨트롤러: ReplicaSet·Deployment·DaemonSet·Job·CronJob | p.17–24, p.90–106 | Dify `api` 롤링 업데이트·롤백, 마이그레이션 Job |
| [Day 3](./Day03_Service_Ingress.md) | Service·DNS·Ingress·Readiness | p.25–52 | Dify `web`/`api` 경로 라우팅 Ingress |
| [Day 4](./Day04_Volume_StatefulSet.md) | Volume·PV/PVC·StorageClass·StatefulSet | p.53–68, p.107–117 | Dify PostgreSQL / Weaviate StatefulSet |
| [Day 5](./Day05_ConfigMap_Secret_RBAC.md) | ConfigMap·Secret·Downward API·ServiceAccount·RBAC | p.69–89, p.131–138 | Archestra MCP 오케스트레이터 권한 설계 |
| [Day 6](./Day06_내부구조_보안.md) | 내부 구조(etcd·API 서버·스케줄러) & 노드/네트워크 보안 | p.118–130, p.139–152 | Pod 생성 흐름 추적, Dify sandbox NetworkPolicy |
| [Day 7](./Day07_리소스_오토스케일링_스케줄링.md) | 리소스·QoS·Quota·HPA·PDB·Taint·Affinity | p.153–192 | Dify worker HPA, GPU 노드 Taint/Affinity |

> 시간이 한 번(90분)뿐이라면 → [요약본: 90분 단일 강의](./요약본_90분_단일강의.md)

### 하루 90분 기본 구성

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | 지난 시간 복습 퀴즈 |
| 0:05–0:50 | 개념 강의 (교재 + Dify/Archestra 예제) |
| 0:50–0:55 | 휴식 |
| 0:55–1:25 | 실습 |
| 1:25–1:30 | 정리 & 다음 시간 예고 |

---

## 실습 환경 준비 (Day 1 이전에 안내)

```bash
# 1) 로컬 클러스터 (택1)
brew install kind kubectl helm
kind create cluster --name k8s-edu --config - <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF

# 2) 확인
kubectl get nodes
kubectl cluster-info

# 3) 실습용 네임스페이스
kubectl create namespace dify
kubectl create namespace archestra
```

> 노드 3개(control-plane 1 + worker 2)로 만들어야 DaemonSet, Affinity, 노드 장애 실습이 의미가 있습니다.

---

## 교재(2019~2023 기준) 대비 최신 버전 변경점 – 강사 참고

교재는 원서 초판 기반이라 일부 명령어/리소스가 현재(K8s 1.30+)와 다릅니다. 강의 중 아래 내용을 함께 안내하세요.

| 교재 내용 | 현재 | 언급 시점 |
|---|---|---|
| Docker 런타임 | containerd / CRI-O (dockershim 1.24에서 제거) | Day 1, Day 6 |
| `kubectl run --generator=run-pod/v1` | `kubectl run nginx --image=nginx` (generator 옵션 제거) | Day 1 |
| `kubectl get po -a` | 옵션 제거, 완료된 Pod도 기본 표시 | Day 2 |
| ReplicationController, `kubectl rolling-update` | Deployment + `kubectl rollout` | Day 2 |
| `--cascade=false` | `--cascade=orphan` | Day 2 |
| `apps/v1beta1` Deployment | `apps/v1` (selector 필수) | Day 2 |
| `--record` | deprecated → `kubernetes.io/change-cause` 어노테이션 | Day 2 |
| gitRepo 볼륨 | deprecated → initContainer로 git clone | Day 4 |
| `default-token-xxxxx` Secret 자동 생성 | 1.24부터 자동 생성 안 함 → Projected(Bound) 토큰 | Day 5 |
| `kubectl get componentstatuses` | deprecated → `kubectl get --raw='/readyz?verbose'` | Day 6 |
| Endpoints | EndpointSlice | Day 3, Day 6 |
| PodSecurityPolicy | **1.25에서 제거** → Pod Security Admission | Day 6 |
| Heapster | metrics-server | Day 7 |
| HPA `autoscaling/v1` | `autoscaling/v2` (behavior 필드로 스케일 속도 조절) | Day 7 |

---

## 교재 그림 사용 안내

- 각 강의 본문에 교재 슬라이드 그림을 넣어 두었습니다 (`images/p<쪽번호>.png`, 슬라이드 한 장 전체).
- 그림 아래 `📖 교재 p.N` 표기로 원본 PDF 쪽수를 확인할 수 있습니다.
- 교재 그림의 `kubia`는 책의 예제 앱입니다. 강의에서는 "kubia = Dify api"로 바꿔 설명하면 예제와 자연스럽게 이어집니다.
- 일부 그림은 예전 구성요소 기준입니다. 설명할 때 바꿔 말해 주세요.
  - ReplicationController → ReplicaSet/Deployment (p.17, 18, 92–94)
  - Heapster → metrics-server (p.169)
  - Docker → containerd (p.123)
  - `extensions/v1beta1` → `networking.k8s.io/v1`, `apps/v1` (Ingress·Deployment 예제 YAML)
- md 미리보기(VS Code, Typora, GitHub 등)에서 그림이 보이려면 `images` 폴더를 md 파일과 같은 위치에 두어야 합니다.

## Dify / Archestra 예제 사용 시 주의

- 예제 매니페스트는 **교육용으로 단순화**한 것입니다. 실제 운영 배포는 공식 Helm 차트를 사용하세요.
  - Dify: 공식 `docker-compose.yaml` 구성(api, worker, web, sandbox, plugin_daemon, ssrf_proxy, nginx, db, redis, weaviate)을 K8s로 옮긴 형태
  - Archestra: `helm upgrade archestra-platform oci://ghcr.io/archestra-ai/helm-charts/archestra-platform --install -n archestra --create-namespace`
- 이미지 태그는 실습 시점의 최신 안정 버전으로 바꿔 쓰세요(예시에는 `<version>` 또는 대표 태그 표기).
- 비밀번호·키는 모두 예시 값입니다. 실습 후 반드시 삭제하세요.
