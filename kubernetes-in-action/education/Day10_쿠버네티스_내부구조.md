# Day 10. 쿠버네티스 내부 구조와 동작 원리

## 학습 목표

1. Control Plane과 노드 구성요소 각각의 역할을 설명할 수 있다.
2. 구성요소들이 **API 서버를 통해서만** 통신하고, **watch** 로 변화를 감지한다는 것을 안다.
3. Deployment 하나를 만들었을 때 일어나는 이벤트의 연쇄를 순서대로 설명할 수 있다.
4. Pod 네트워크와 Service(kube-proxy)의 동작 원리를 이해한다.
5. 고가용성(HA) 클러스터의 구성을 안다.

---

## 1. 아키텍처 (11.1절)

![그림 11.1](./images/fig11_01.png)
_📖 Kubernetes in Action 그림 11.1 (p.311) — Control Plane(etcd, API 서버, 스케줄러, 컨트롤러 매니저)과 워커 노드(Kubelet, kube-proxy, 컨테이너 런타임)_

| 위치          | 구성요소                                                        |
| ------------- | --------------------------------------------------------------- |
| Control Plane | etcd, API 서버, 스케줄러, 컨트롤러 매니저                       |
| 워커 노드     | Kubelet, kube-proxy, 컨테이너 런타임                            |
| 애드온        | DNS(CoreDNS), Ingress 컨트롤러, 대시보드, CNI 네트워크 플러그인 |

**핵심 원칙**

- 구성요소들은 서로 **직접 통신하지 않고, 오직 API 서버하고만** 통신합니다.
- **etcd와 직접 대화하는 것은 API 서버뿐**입니다.
- (예외: `kubectl logs/exec/port-forward` 는 API 서버가 Kubelet에 연결)

```bash
kubectl get componentstatuses     # ⚠️ deprecated. 최신: kubectl get --raw='/readyz?verbose'
kubectl get po -n kube-system -o wide
```

- Control Plane 구성요소는 보통 **Static Pod**(Kubelet이 로컬 매니페스트 파일로 실행)로 동작하고, Kubelet은 시스템 서비스로 실행됩니다.

---

## 2. etcd (11.1.2)

- 모든 리소스(Pod, Service, Secret…)를 저장하는 **분산 key-value 저장소**. 쿠버네티스 유일의 상태 저장소.
- 저장 경로 예: `/registry/pods/default/kubia-159041347-wt6ga`
- API 서버만 접근하므로 **낙관적 잠금**(resourceVersion)과 검증을 한곳에서 처리할 수 있습니다.

**여러 인스턴스와 합의 (RAFT)**

- etcd는 홀수 개(3, 5, 7)로 운영합니다. 상태를 바꾸려면 **과반수(quorum)** 동의가 필요합니다.

![그림 11.2](./images/fig11_02.png)
_📖 Kubernetes in Action 그림 11.2 (p.315) — 네트워크가 둘로 쪼개지면(split-brain) 과반수를 가진 쪽만 상태 변경을 받아들인다_

> 왜 홀수? 4대는 과반수가 3대 필요 → 1대 장애만 견딤(3대와 같음). 5대면 2대 장애까지 견딤.

---

## 3. API 서버 (11.1.3)

모든 구성요소와 사용자의 **유일한 관문**. 요청이 들어오면:

![그림 11.3](./images/fig11_03.png)
_📖 Kubernetes in Action 그림 11.3 (p.316) — API 서버 동작: 인증 플러그인 → 인가 플러그인 → 승인 제어(Admission Control) 플러그인 → 리소스 검증 → etcd 저장_

| 단계                              | 하는 일                                                                    |
| --------------------------------- | -------------------------------------------------------------------------- |
| **인증 (Authentication)**         | 누구인가? (인증서, 토큰)                                                   |
| **인가 (Authorization)**          | 이 일을 해도 되나? (RBAC, Day 11)                                          |
| **승인 제어 (Admission Control)** | 요청을 수정하거나 거부 (예: 기본값 채우기, ResourceQuota 확인, LimitRange) |
| 검증 후 저장                      | etcd에 저장하고 응답                                                       |

**Watch: 변화 알림**
API 서버는 아무것도 "만들지" 않습니다. 단지 저장하고, **관심 있는 구성요소에 변경을 알릴 뿐**입니다.

![그림 11.4](./images/fig11_04.png)
_📖 Kubernetes in Action 그림 11.4 (p.318) — 객체가 바뀌면 API 서버가 그 객체를 watch하는 모든 클라이언트에게 변경된 객체를 보낸다_

```bash
kubectl get pods --watch
kubectl get pods -o yaml --watch    # 바뀐 전체 객체가 흘러나옴
```

---

## 4. 스케줄러 (11.1.4)

- **새로 만들어진(노드가 비어 있는) Pod**를 watch → 적절한 노드를 골라 Pod 정의의 `nodeName`을 **업데이트**할 뿐입니다.
- 실제 실행은 Kubelet이 그 업데이트를 보고 합니다.

**노드 선택 2단계**

![그림 11.5](./images/fig11_05.png)
_📖 Kubernetes in Action 그림 11.5 (p.320) — 1) 조건에 맞는 노드를 거르고(필터링) 2) 남은 노드에 점수를 매겨 최고점 노드를 고른다_

1. **필터링**: 자원(requests)이 충분한가? nodeSelector/Affinity 맞나? 포트 충돌 없나? Taint를 견디나? 볼륨 붙일 수 있나?
2. **점수 매기기**: 자원이 고르게 분산되는가, 같은 서비스의 Pod가 흩어지는가 등. 같은 점수면 돌아가며.

> 스케줄러는 여러 개 둘 수 있습니다. Pod에 `schedulerName` 으로 지정.

---

## 5. 컨트롤러 매니저의 컨트롤러들 (11.1.5)

"원하는 상태 → 실제 상태"로 맞추는 **조정 루프**들의 모음. 리소스마다 컨트롤러가 있습니다:
Replication, ReplicaSet, DaemonSet, Job, Deployment, StatefulSet, Node, Service, Endpoints, Namespace, PersistentVolume 컨트롤러 등.

- 모두 API 서버를 **watch** 하고, 필요한 리소스를 API 서버를 통해 만들고/수정하고/지웁니다.
- 컨트롤러끼리도 **서로 직접 대화하지 않습니다.** (Kubelet에 직접 명령하지도 않음)

![그림 11.6](./images/fig11_06.png)
_📖 Kubernetes in Action 그림 11.6 (p.323) — Replication Manager는 RC와 Pod를 watch하고, 필요하면 Pod 리소스를 만들거나 지운다_

![그림 11.7](./images/fig11_07.png)
_📖 Kubernetes in Action 그림 11.7 (p.325) — Endpoints 컨트롤러는 Service와 Pod를 watch하고, Endpoints 리소스를 관리한다_

| 컨트롤러                 | 하는 일                                         |
| ------------------------ | ----------------------------------------------- |
| ReplicaSet/DaemonSet/Job | 템플릿으로 **Pod 리소스**를 생성 (실행은 안 함) |
| Deployment               | 롤아웃 전략에 따라 **ReplicaSet**을 생성·조정   |
| StatefulSet              | Pod + PVC 생성, 순서 관리                       |
| Node                     | 노드 목록 관리, 응답 없는 노드의 Pod 퇴출       |
| Endpoints                | Service 셀렉터에 맞는 Ready Pod의 IP 목록 유지  |
| Namespace                | 네임스페이스 삭제 시 안의 리소스 모두 삭제      |
| PersistentVolume         | PVC에 맞는 PV 바인딩                            |

---

## 6. Kubelet (11.1.6)

워커 노드의 **현장 감독**.

1. 노드를 API 서버에 등록.
2. 자기 노드에 스케줄된 Pod를 watch → 컨테이너 런타임에 컨테이너 실행 지시.
3. 컨테이너 상태·이벤트·자원 사용량을 API 서버에 보고.
4. Liveness Probe 실행, 실패 시 재시작.
5. Pod가 삭제되면 컨테이너 종료.

![그림 11.8](./images/fig11_08.png)
_📖 Kubernetes in Action 그림 11.8 (p.327) — Kubelet은 API 서버의 Pod 정의와 로컬 매니페스트 디렉터리(Static Pod) 둘 다로 Pod를 실행한다_

> ⚠️ 최신 버전: 그림의 "Docker, rkt" 대신 지금은 **CRI**(Container Runtime Interface)로 **containerd / CRI-O** 를 사용합니다.

---

## 7. kube-proxy (11.1.7)

Service IP:포트로 온 요청이 실제 Pod로 가도록 **노드의 네트워크 규칙을 설정**합니다.

![그림 11.9](./images/fig11_09.png)
_📖 Kubernetes in Action 그림 11.9 (p.327) — 초기 userspace 모드: 실제 프록시 프로세스(kube-proxy)를 거쳐 Pod로 전달_

![그림 11.10](./images/fig11_10.png)
_📖 Kubernetes in Action 그림 11.10 (p.328) — iptables 모드: 커널의 iptables 규칙이 바로 Pod로 보낸다 (프록시 프로세스를 거치지 않음)_

| 모드            | 특징                                         |
| --------------- | -------------------------------------------- |
| userspace       | 실제 프록시. 느림 (⚠️ 제거됨)                |
| **iptables**    | 커널에서 처리, 빠름. Pod는 랜덤 선택         |
| IPVS / nftables | 대규모 클러스터용, 다양한 부하 분산 알고리즘 |

---

## 8. 구성요소의 협력 (11.2절)

![그림 11.11](./images/fig11_11.png)
_📖 Kubernetes in Action 그림 11.11 (p.330) — 구성요소들이 API 서버를 통해 API 객체를 watch하는 모습_

### Deployment를 만들면 일어나는 일

![그림 11.12](./images/fig11_12.png)
_📖 Kubernetes in Action 그림 11.12 (p.331) — Deployment 리소스를 API 서버에 올렸을 때 일어나는 이벤트의 연쇄_

1. `kubectl` → API 서버: Deployment 생성 (etcd 저장)
2. **Deployment 컨트롤러**가 알림 받음 → **ReplicaSet** 생성
3. **ReplicaSet 컨트롤러**가 알림 받음 → 템플릿으로 **Pod 리소스** 생성 (아직 노드 없음)
4. **스케줄러**가 노드 없는 Pod를 알림 받음 → 노드 선택, Pod의 `nodeName` 업데이트
5. 해당 노드의 **Kubelet**이 알림 받음 → 컨테이너 런타임에 실행 지시
6. 컨테이너 실행

```bash
kubectl get events --watch     # 각 단계에서 구성요소가 남기는 Event 리소스
```

> 💡 이 구조 덕분에 하나의 구성요소가 잠시 죽어도, 다시 살아나면 API 서버에서 현재 상태를 읽어 **이어서** 일을 합니다. 구성요소 간 결합이 느슨합니다.

---

## 9. Pod의 정체 (11.3절)

Pod를 하나 만들면 노드에서는 컨테이너가 하나 더 보입니다: **pause 컨테이너 (Pod 인프라 컨테이너)**.

- Pod의 **리눅스 네임스페이스(네트워크 등)를 소유**하고 붙잡아 두는 역할.
- 앱 컨테이너들은 이 네임스페이스에 들어가 실행 → 앱 컨테이너가 재시작돼도 IP가 유지됨.

![그림 11.13](./images/fig11_13.png)
_📖 Kubernetes in Action 그림 11.13 (p.334) — 컨테이너 2개짜리 Pod는 실제로 3개의 컨테이너가 같은 리눅스 네임스페이스를 공유한다_

---

## 10. Pod 간 네트워크 (11.4절)

쿠버네티스가 요구하는 것: **모든 Pod는 NAT 없이 서로의 실제 IP로 통신**할 수 있어야 한다. 구현은 **CNI 플러그인**(Calico, Flannel, Cilium 등)이 담당.

![그림 11.14](./images/fig11_14.png)
_📖 Kubernetes in Action 그림 11.14 (p.335) — Pod A가 보낸 패킷의 출발지 IP가 그대로 Pod B에 도착해야 한다 (NAT 없음)_

**같은 노드**: Pod마다 가상 이더넷 쌍(veth pair)으로 노드의 브리지에 연결.

![그림 11.15](./images/fig11_15.png)
_📖 Kubernetes in Action 그림 11.15 (p.336) — 같은 노드의 Pod들은 veth 쌍으로 같은 브리지에 연결된다_

**다른 노드**: 노드마다 겹치지 않는 Pod IP 대역을 쓰고, 노드 간 라우팅(또는 오버레이 네트워크)으로 연결.

![그림 11.16](./images/fig11_16.png)
_📖 Kubernetes in Action 그림 11.16 (p.337) — 다른 노드의 Pod끼리 통신하려면 노드들의 브리지가 어떤 방식으로든 연결되어야 한다_

---

## 11. Service의 구현 (11.5절)

- Service IP는 **어디에도 할당되지 않은 가상 IP**입니다 (그래서 ping이 안 됨).
- kube-proxy가 Service와 Endpoints를 watch → **모든 노드**의 iptables 규칙을 갱신.
- 패킷이 노드를 떠나기 전에 목적지가 Service IP:포트 → **랜덤 Pod IP:포트로 바꿔치기(DNAT)**.

![그림 11.17](./images/fig11_17.png)
_📖 Kubernetes in Action 그림 11.17 (p.340) — Service의 가상 IP:포트로 보낸 패킷이 iptables 규칙에 의해 무작위 Pod로 목적지가 바뀐다_

---

## 12. 고가용성 클러스터 (11.6절)

- **앱의 HA**: 복제본 여러 개 (Deployment). 복제가 불가능한 앱은 **리더 선출**(하나만 활성, 나머지 대기).
- **Control Plane의 HA**:

![그림 11.18](./images/fig11_18.png)
_📖 Kubernetes in Action 그림 11.18 (p.342) — 마스터 3대의 HA 클러스터: etcd·API 서버는 모두 활성, 앞에 로드밸런서_

| 구성요소                  | 여러 개 실행 시                          |
| ------------------------- | ---------------------------------------- |
| etcd                      | 모두 활성 (RAFT로 합의)                  |
| API 서버                  | 모두 활성 (무상태, 로드밸런서 뒤)        |
| 스케줄러, 컨트롤러 매니저 | **하나만 활성** (리더 선출), 나머지 대기 |

![그림 11.19](./images/fig11_19.png)
_📖 Kubernetes in Action 그림 11.19 (p.343) — 컨트롤러 매니저와 스케줄러는 하나만 활성이고 나머지는 리더가 되기를 기다린다_

> ⚠️ 최신 버전: 리더 선출에 Endpoints 어노테이션 대신 **Lease** 객체를 씁니다 (`kubectl get lease -n kube-system`).

---

## 13. 실습 (15분)

```bash
# 1) Control Plane 구성요소와 Static Pod 매니페스트
kubectl get po -n kube-system -o wide
docker exec kia-control-plane ls /etc/kubernetes/manifests    # kind 기준
#   etcd.yaml kube-apiserver.yaml kube-controller-manager.yaml kube-scheduler.yaml

# 2) 이벤트 연쇄 관찰 (터미널 2개)
kubectl get events --watch                                        # 터미널 A
kubectl create deployment kubia --image=luksa/kubia --replicas=2  # 터미널 B
#   A에서: ScalingReplicaSet(deployment-controller) → SuccessfulCreate(replicaset-controller)
#          → Scheduled(default-scheduler) → Pulling/Pulled/Created/Started(kubelet)

# 3) Pod를 watch로 보기 (Pod 정의가 단계별로 바뀌는 모습)
kubectl scale deployment kubia --replicas=3
kubectl get po -o wide --watch

# 4) pause 컨테이너 확인 (kind 노드는 containerd)
NODE=$(kubectl get po -l app=kubia -o jsonpath='{.items[0].spec.nodeName}')
docker exec $NODE crictl pods | head
docker exec $NODE crictl ps | grep kubia

# 5) Service의 iptables 규칙
kubectl expose deployment kubia --port=80 --target-port=8080
docker exec $NODE iptables-save | grep kubia | head

# 6) 리더 선출 Lease
kubectl get lease -n kube-system

# 7) etcd에 저장된 키 (kind)
kubectl -n kube-system exec etcd-kia-control-plane -- sh -c \
 'ETCDCTL_API=3 etcdctl --cacert /etc/kubernetes/pki/etcd/ca.crt --cert /etc/kubernetes/pki/etcd/server.crt \
  --key /etc/kubernetes/pki/etcd/server.key get /registry/deployments --prefix --keys-only'

kubectl delete deployment kubia; kubectl delete svc kubia
```

---

## 정리

- 모든 구성요소는 **API 서버하고만** 통신, etcd는 API 서버만 접근.
- API 서버: 인증 → 인가 → 승인 제어 → 저장 → watch 알림.
- 스케줄러는 노드만 정해 주고, 컨트롤러는 리소스만 만들고, **실제 실행은 Kubelet**.
- Pod = pause 컨테이너 + 앱 컨테이너. Pod 네트워크는 NAT 없는 평평한 네트워크(CNI).
- Service = 가상 IP + kube-proxy가 만든 iptables 규칙.
- HA: etcd·API 서버는 모두 활성, 스케줄러·컨트롤러 매니저는 리더 하나.

## 퀴즈

1. etcd에 직접 접근하는 유일한 구성요소는?
2. 스케줄러가 Pod를 노드에 배치할 때 실제로 하는 일은?
3. ReplicaSet 컨트롤러가 Pod를 만들 때 Kubelet에 직접 명령하나?
4. pause 컨테이너의 역할은?
5. etcd를 4대가 아닌 3대나 5대로 운영하는 이유는?

<details><summary>정답</summary>

1. API 서버.
2. 노드를 골라 API 서버를 통해 Pod 정의의 nodeName을 업데이트한다. 실행은 Kubelet이 한다.
3. 아니다. API 서버에 Pod 리소스를 만들 뿐이고, Kubelet이 watch로 알아챈다.
4. Pod의 리눅스 네임스페이스(특히 네트워크)를 소유해서, 앱 컨테이너가 재시작돼도 IP 등이 유지되게 한다.
5. 과반수 합의 때문. 4대는 3대와 같은 1대 장애만 견디므로 이득이 없다.
</details>

## 다음 시간 예고

API 서버에 누가 무엇을 할 수 있는지 정하는 **RBAC**, 그리고 Pod와 네트워크를 안전하게 만드는 방법을 배웁니다.
