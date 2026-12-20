# Kubernetes 입문 과정 – "Kubernetes in Action" 기반 (14일 × 90분)

> 참고 교재: Marko Lukša, *Kubernetes in Action* (Manning, 1판) – `kubernetes-in-action.pdf`
> 실습 코드: 바로 상위 폴더의 `../ChapterXX/` (책의 공식 예제 코드, 아래 "폴더 구성" 참고)
> 대상: 쿠버네티스를 처음 배우는 사람 (리눅스 명령어를 조금 다뤄 본 정도)
> 그림: 책의 그림을 잘라 `images/figCC_NN.png`(CC=장, NN=그림 번호)로 넣었습니다. 내부 교육용으로만 사용하세요.

---

## 과정 구성

| Day | 주제 | 책의 장 | 핵심 실습 |
|---|---|---|---|
| [Day 1](./Day01_쿠버네티스_소개.md) | 왜 쿠버네티스인가: 마이크로서비스, 컨테이너, 쿠버네티스 구조 | 1장 | 컨테이너와 VM 비교, 클러스터 준비 |
| [Day 2](./Day02_Docker와_첫_배포.md) | Docker 이미지 만들기와 쿠버네티스 첫 배포 | 2장 | kubia 이미지 빌드 → 배포 → 노출 → 스케일 |
| [Day 3](./Day03_Pod.md) | Pod: 쿠버네티스의 기본 단위, 라벨·어노테이션·네임스페이스 | 3장 | YAML로 Pod 만들기, 라벨 셀렉터 |
| [Day 4](./Day04_ReplicationController와_컨트롤러.md) | Liveness Probe, ReplicaSet, DaemonSet, Job, CronJob | 4장 | 자가 치유, 노드별 Pod, 배치 작업 |
| [Day 5](./Day05_Service.md) | Service, 외부 노출, Ingress, Readiness Probe | 5장 | Service·NodePort·Ingress 만들기 |
| [Day 6](./Day06_Volume.md) | Volume, PersistentVolume, PVC, 동적 프로비저닝 | 6장 | MongoDB 데이터 유지 |
| [Day 7](./Day07_ConfigMap_Secret_DownwardAPI.md) | ConfigMap, Secret, Downward API, Pod 안에서 API 서버 호출 | 7–8장 | fortune 앱 설정 분리 |
| [Day 8](./Day08_Deployment.md) | 무중단 업데이트: Deployment, 롤링 업데이트, 롤백 | 9장 | kubia v1 → v2 → v3 롤아웃·롤백 |
| [Day 9](./Day09_StatefulSet.md) | 상태 있는 앱: StatefulSet | 10장 | Pod별 고정 이름·전용 스토리지 |
| [Day 10](./Day10_쿠버네티스_내부구조.md) | 쿠버네티스 내부 구조와 동작 원리 | 11장 | Pod 생성 이벤트 추적 |
| [Day 11](./Day11_보안_RBAC_네트워크.md) | API 서버 보안(ServiceAccount, RBAC), 노드·네트워크 보안 | 12–13장 | Role/RoleBinding, NetworkPolicy |
| [Day 12](./Day12_리소스관리_오토스케일링.md) | requests/limits, QoS, LimitRange, ResourceQuota, HPA | 14–15장 | HPA 부하 테스트 |
| [Day 13](./Day13_고급스케줄링_모범사례.md) | Taint/Toleration, Affinity, 앱 개발 모범 사례, 쿠버네티스 확장 | 16–18장 | GPU 노드 배치, 우아한 종료 |
| [Day 14](./Day14_TroubleShooting.md) | 트러블슈팅: 비정상 Pod 원인 찾기, sleep 디버깅, kubectl debug | 보충 | 고장 난 Pod 4종 원인 찾기 |

### 하루 90분 기본 구성

| 시간 | 내용 |
|---|---|
| 0:00–0:05 | 지난 시간 복습 |
| 0:05–0:50 | 개념 강의 (책 그림과 함께) |
| 0:50–0:55 | 휴식 |
| 0:55–1:25 | 실습 |
| 1:25–1:30 | 정리 & 퀴즈 |

---

## 폴더 구성

강의의 실습 명령은 책의 예제 코드 안에 이 저장소가 `education/` 폴더로 들어 있는 구조를 전제로 합니다.

```
kubernetes-in-action/          ← 책 예제 코드 (https://github.com/luksa/kubernetes-in-action)
├── Chapter02/ … Chapter18/
└── education/                 ← 이 저장소 (강의 자료)
    ├── README.md
    ├── Day01 ~ Day14 .md
    └── images/
```

```bash
git clone https://github.com/luksa/kubernetes-in-action.git
cd kubernetes-in-action
git clone https://github.com/cloud-jeong/learning-kubernetes.git education
cd education        # 실습은 항상 여기서 시작 (cd ../ChapterXX)
```

## 실습 환경 준비 (Day 1 전에 안내)

책은 Minikube와 GKE를 사용합니다. 교육장에서는 아래 중 하나를 권장합니다.

```bash
# macOS 기준
brew install kubectl kind minikube docker

# 방법 A) Minikube (책과 가장 비슷)
minikube start --nodes 3

# 방법 B) kind (가볍고 빠름)
cat <<'EOF' | kind create cluster --name kia --config -
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF

kubectl get nodes      # 노드 3개가 Ready면 준비 완료
```

> 노드를 3개 이상 만들어야 DaemonSet, 노드 장애, Affinity 실습이 의미가 있습니다.

---

## 책(2017년) 이후 바뀐 점 – 강사 참고

책은 쿠버네티스 1.7~1.9 시절에 쓰였습니다. 개념은 그대로지만 명령어와 API 버전 일부가 바뀌었습니다. 각 강의 본문에도 해당 위치에 `⚠️ 최신 버전` 표시로 적어 두었습니다.

| 책의 내용 | 현재 (1.30+) | 관련 Day |
|---|---|---|
| `kubectl run kubia --image=... --generator=run/v1` (RC 생성) | `kubectl create deployment kubia --image=...` | 2 |
| ReplicationController 중심 설명 | ReplicaSet + **Deployment**를 사용 (RC는 레거시) | 2, 4, 8 |
| `kubectl rolling-update` | 제거됨 → `kubectl rollout` | 8 |
| `apps/v1beta1`, `apps/v1beta2`, `extensions/v1beta1` | `apps/v1`, `networking.k8s.io/v1` (Ingress) | 4, 5, 8 |
| `kubectl delete rc --cascade=false` | `--cascade=orphan` | 4 |
| `kubectl get po --show-all` | 옵션 제거 (완료된 Pod도 기본 표시) | 4 |
| `gitRepo` 볼륨 | deprecated → initContainer로 `git clone` | 6 |
| `default-token-xxxxx` Secret 자동 생성 | 1.24부터 자동 생성 안 함 → 만료 시간이 있는 projected 토큰 | 7, 12 |
| Docker가 컨테이너 런타임 | containerd / CRI-O (dockershim 1.24에서 제거) | 1, 10 |
| Endpoints | EndpointSlice (Endpoints도 아직 조회 가능) | 5, 10 |
| PodSecurityPolicy | **1.25에서 제거** → Pod Security Admission | 11 |
| Heapster | 폐기 → **metrics-server** | 12 |
| HPA `autoscaling/v1` | `autoscaling/v2` (behavior로 스케일 속도 조절) | 12 |
| Helm v2의 Tiller | Helm 3에서 Tiller 제거 | 13 |
| `--record` 옵션 | deprecated → `kubernetes.io/change-cause` 어노테이션 | 8 |

---

## 그림 사용 안내

- 그림 아래 `📖 그림 N.M` 표기는 책의 그림 번호입니다. 원문을 찾을 때 사용하세요.
- 그림 속 영어 문구는 본문에서 한글로 풀어 설명했습니다.
- md 미리보기(VS Code, Typora 등)에서 그림이 보이려면 `images` 폴더가 md 파일과 같은 위치에 있어야 합니다.
- 책의 그림은 저작권이 있는 자료입니다. 사내 교육 범위를 넘어 외부에 공개·배포하지 마세요.

