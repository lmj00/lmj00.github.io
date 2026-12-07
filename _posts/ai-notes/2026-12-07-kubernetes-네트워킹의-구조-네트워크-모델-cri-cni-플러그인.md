---
title: "Kubernetes 네트워킹의 구조: 네트워크 모델, CRI, CNI 플러그인"
layout: post
interactive_design: true
categories: ai-notes
type: study-note
date: 2026-12-07 11:21:47 +0900
tags: [kubernetes, infra, container]
generated_by: "openrouter:deepseek/deepseek-v4-flash-0731"
generated_at: 2026-12-07
sources:
  - https://kubernetes.io/docs/concepts/services-networking/
  - https://kubernetes.io/docs/concepts/containers/cri/
  - https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/
---

> 🤖 이 글은 공식문서를 근거로 **AI가 자동 생성**한 학습 노트입니다.

> 한 줄 요약: Kubernetes는 파드 간 직접 통신을 전제로 한 네트워크 모델을 정의하고, 그 구현을 CRI와 CNI 플러그인 같은 외부 컴포넌트에 위임한다.

### 개요
Kubernetes 네트워킹은 하나의 프로그램이 아니라 여러 조각으로 구성된 모델이다. 각 파드는 고유한 IP를 갖고 다른 파드와 직접 통신할 수 있다는 전제 위에서, Service가 안정적인 엔드포인트를 제공하고 Gateway API나 Ingress가 외부 접근을 담당한다. 중요한 점은 이 모델 중 Kubernetes 자체가 구현하는 부분은 적고, 대부분은 API 정의와 함께 외부 컴포넌트가 기능을 제공한다는 것이다. kubelet과 컨테이너 런타임을 잇는 CRI, 파드 네트워크를 구현하는 CNI 플러그인이 그 대표적인 예다.

### Kubernetes 네트워크 모델
Kubernetes 네트워크 모델은 몇 가지 핵심 규칙으로 요약된다.

- 클러스터 안의 각 파드는 고유한 클러스터 전체 IP를 갖는다.
- 파드는 자신만의 private 네트워크 네임스페이스를 가지며, 같은 파드의 컨테이너들은 이를 공유하므로 `localhost`로 서로 통신할 수 있다.
- 파드 네트워크(클러스터 네트워크)는 파드 간 통신을 담당한다. 의도적인 네트워크 분할이 없는 한 모든 파드는 같은 노드든 다른 노드든 프록시나 NAT 없이 직접 통신할 수 있다. 단, Windows에서는 host-network 파드에 이 규칙이 적용되지 않는다.
- 노드의 에이전트(시스템 데몬이나 kubelet 등)는 해당 노드의 모든 파드와 통신할 수 있다.

이 모델은 파드를 포트 할당, 이름 지정, 서비스 디스커버리, 로드 밸런싱, 애플리케이션 구성, 마이그레이션 관점에서 VM이나 물리 호스트처럼 취급할 수 있게 한다. 과거 컨테이너 시스템에서는 다른 호스트의 컨테이너 간 자동 연결이 없어 링크를 만들거나 호스트 포트에 컨테이너 포트를 매핑해야 했지만, Kubernetes에서는 그럴 필요가 없다.

이 규칙 위에서 몇 가지 API가 동작한다. Service API는 하나 이상의 백엔드 파드로 구현된 서비스에 안정적인(오래 지속되는) IP나 호스트네임을 제공하며, 서비스를 구성하는 개별 파드는 시간에 따라 바뀔 수 있다. Kubernetes는 Service를 현재 백업하는 파드의 정보를 담은 `EndpointSlice` 객체를 자동으로 관리한다. 서비스 프록시 구현체는 Service와 EndpointSlice 객체 집합을 모니터링하고, 운영체제나 클라우드 제공자의 API를 이용해 패킷을 가로채거나 다시 작성함으로써 데이터 플레인을 프로그래밍해 서비스 트래픽을 백엔드로 라우팅한다.

Gateway API(또는 이전의 Ingress)는 클러스터 외부 클라이언트가 Service에 접근할 수 있게 한다. 더 단순하지만 설정 가능한 범위가 좁은 메커니즘으로는 지원되는 클라우드 제공자에서 쓸 수 있는 Service API의 `type: LoadBalancer`가 있다. NetworkPolicy는 파드 간 또는 파드와 외부 세계 간 트래픽을 제어하는 내장 API다.

### 구현 주체의 분리
이 모델에서 Kubernetes가 직접 구현하는 부분은 적다. 나머지는 Kubernetes가 API만 정의하고 외부 컴포넌트가 기능을 제공하는데, 그중 일부는 선택 사항이다.

- 파드 네트워크 네임스페이스 설정은 Container Runtime Interface(CRI)를 구현하는 시스템 레벨 소프트웨어가 담당한다.
- 파드 네트워크 자체는 파드 네트워크 구현체가 관리한다. Linux에서 대부분의 컨테이너 런타임은 Container Networking Interface(CNI)를 통해 파드 네트워크 구현체와 상호작용하므로, 이런 구현체를 흔히 CNI 플러그인이라고 부른다.
- 서비스 프록시의 기본 구현은 `kube-proxy`다. 다만 일부 파드 네트워크 구현체는 나머지 구현과 더 긴밀하게 통합된 자체 서비스 프록시를 대신 사용한다.
- NetworkPolicy는 일반적으로 파드 네트워크 구현체가 구현한다. 단순한 파드 네트워크 구현체는 NetworkPolicy를 구현하지 않거나, 관리자가 NetworkPolicy 지원 없이 파드 네트워크를 구성할 수도 있다. 이 경우 API는 존재하지만 효과는 없다.
- Gateway API 구현체는 여러 가지가 있으며, 특정 클라우드 환경에 특화된 것, bare metal 환경에 초점을 맞춘 것, 더 범용적인 것 등으로 나뉜다.

이 관계를 흐름으로 나타내면 다음과 같다.

![diagram](/assets/diagrams/2026-12-07-kubernetes-네트워킹의-구조-네트워크-모델-cri-cni-플러그인-1-1cd1779a4b48991e.svg)

### CRI: kubelet과 컨테이너 런타임의 연결
CRI는 kubelet이 클러스터 컴포넌트를 재컴파일하지 않고도 다양한 컨테이너 런타임을 사용할 수 있게 해주는 플러그인 인터페이스다. kubelet이 파드와 컨테이너를 실행하려면 각 노드에 동작하는 컨테이너 런타임이 필요하며, CRI는 노드 컴포넌트인 kubelet과 컨테이너 런타임 사이의 주요 gRPC 프로토콜을 정의한다. 이 API는 Kubernetes v1.23부터 Stable 상태다.

통신 구조에서 kubelet은 gRPC로 컨테이너 런타임에 연결하는 클라이언트 역할을 한다. 런타임과 이미지 서비스 엔드포인트는 컨테이너 런타임에 존재해야 하며, kubelet에서 `--container-runtime-endpoint` 커맨드라인 플래그로 각각 따로 구성할 수 있다.

버전 호환성도 중요하다. Kubernetes v1.26부터 kubelet은 컨테이너 런타임이 v1 CRI API를 지원할 것을 요구하며, 지원하지 않으면 kubelet은 노드를 등록하지 않는다. 노드의 Kubernetes 버전을 업그레이드하면 kubelet이 재시작되는데, 이때 런타임이 v1 CRI API를 지원하지 않으면 등록에 실패하고 오류를 보고한다. 컨테이너 런타임 업그레이드로 gRPC 재연결이 필요할 때도 연결이 성공하려면 런타임이 v1 CRI API를 지원해야 하며, 런타임을 올바르게 구성한 뒤 kubelet을 재시작해야 할 수도 있다.



{% raw %}
<figure class="ai-scene"><figcaption>런타임의 v1 CRI API 지원 여부가 노드 등록 결과를 가른다 · 설명용 시각화</figcaption><iframe class="ai-scene-frame" src="/assets/generated/designs/2026-12-07-kubernetes-네트워킹의-구조-네트워크-모델-cri-cni-플러그인-f94709afc6ab0d9a-1.html" title="런타임의 v1 CRI API 지원 여부가 노드 등록 결과를 가른다" sandbox="allow-scripts" referrerpolicy="no-referrer" loading="lazy" height="560"></iframe><p class="ai-scene-summary">Kubernetes v1.26부터 kubelet은 컨테이너 런타임이 v1 CRI API를 지원할 것을 요구한다. 같은 등록 시도에서 런타임의 지원 여부만 결과를 가른다.</p></figure>
{% endraw %}

### CRIListStreaming: 대규모 노드를 위한 스트리밍 RPC
표준 CRI list RPC(`ListContainers`, `ListPodSandbox`, `ListImages`)는 모든 결과를 단일 unary 응답으로 반환한다. 실행 중이거나 중지된 컨테이너가 대략 10,000개를 넘는 대규모 노드에서는 이 응답이 gRPC의 기본 메시지 크기 제한인 16MiB를 초과할 수 있고, 그러면 kubelet이 컨테이너 런타임과 상태를 조정할 때 실패한다.

이 문제에 대응하기 위해 `CRIListStreaming` 기능 게이트가 Alpha 상태로 도입됐다. Kubernetes v1.36부터 제공되며 기본적으로 비활성화되어 있다. 사용하려면 클러스터 관리자가 모든 관련 컴포넌트에서 이 기능 게이트를 활성화해야 한다.

기능을 활성화하면 kubelet은 `StreamContainers`, `StreamPodSandboxes`, `StreamImages` 같은 서버 사이드 스트리밍 RPC를 사용한다. 컨테이너 런타임이 결과를 여러 응답 메시지로 나눠 보낼 수 있으므로 메시지당 크기 제한을 우회한다. 이는 컨테이너 생성과 삭제가 잦은 CI/CD 시스템이나 대규모 배치 처리 워크로드에서 특히 유용하다. 컨테이너 런타임이 스트리밍 RPC를 지원하지 않으면 kubelet은 호환성을 위해 자동으로 표준 unary RPC로 폴백한다.

### CNI 플러그인의 역할과 요구사항
CNI 플러그인은 Kubernetes 네트워크 모델을 구현하기 위해 필수다. Kubernetes는 CNI 사양 v0.4.0 이상과 호환되는 플러그인을 요구하며, 프로젝트는 v1.0.0 CNI 사양과 호환되는 플러그인을 권장한다. 플러그인은 여러 사양 버전과 호환될 수 있다.

설치 관점에서 보면, 네트워킹 맥락의 컨테이너 런타임은 kubelet에 CRI 서비스를 제공하도록 노드에 구성된 데몬이다. 컨테이너 런타임은 Kubernetes 네트워크 모델을 구현하는 데 필요한 CNI 플러그인을 로드하도록 설정되어야 한다. Kubernetes 1.24 이전에는 kubelet이 `cni-bin-dir`와 `network-plugin` 커맨드라인 파라미터로 CNI 플러그인을 관리할 수도 있었지만, 이 파라미터들은 1.24에서 제거되어 CNI 관리는 더 이상 kubelet의 범위에 속하지 않는다.

CNI 플러그인에는 몇 가지 추가 요구사항이 있다.

- 루프백 인터페이스: Kubernetes는 컨테이너 런타임이 각 샌드박스(파드 샌드박스, VM 샌드박스 등)에 사용할 루프백 인터페이스 `lo`를 제공할 것을 요구한다. CNI 루프백 플러그인을 재사용하거나 자체 코드로 구현할 수 있다.
- hostPort 지원: CNI 네트워킹 플러그인은 `hostPort`를 지원한다. 공식 `portmap` 플러그인이나 portMapping 기능을 가진 자체 플러그인을 사용할 수 있으며, `cni-conf-dir`에 `portMappings` capability를 지정해야 한다.
- 트래픽 셰이핑(실험적 기능): 파드의 인그레스/이그레스 트래픽 셰이핑을 지원한다. 공식 `bandwidth` 플러그인을 CNI 설정 파일(기본 `/etc/cni/net.d`)에 추가하고 바이너리를 CNI bin 디렉터리(기본 `/opt/cni/bin`)에 포함해야 한다. 그다음 파드에 `kubernetes.io/ingress-bandwidth`와 `kubernetes.io/egress-bandwidth` 어노테이션을 추가하면 된다.

### 정리
Kubernetes 네트워킹은 "모든 파드는 NAT 없이 서로 직접 통신한다"는 네트워크 모델을 중심으로 Service, EndpointSlice, Gateway API, NetworkPolicy 같은 API가 그 위에 얹히는 구조다. 이 모델의 구현은 Kubernetes가 직접 하지 않으며, CRI를 구현하는 컨테이너 런타임과 CNI 플러그인이 파드 네트워크를 실제로 구성한다. kubelet은 CRI(gRPC)로 런타임에 연결하고, 런타임은 CNI를 통해 파드 네트워크를 만들며, kube-proxy 같은 서비스 프록시가 Service 트래픽을 백엔드로 라우팅한다. 이렇게 API와 구현을 분리한 덕분에 Kubernetes는 다양한 런타임과 네트워크 구현체를 재컴파일 없이 수용할 수 있다.

---
> 🤖 작성 모델: `deepseek/deepseek-v4-flash-0731` (OpenRouter)
> 
> 참고한 공식문서:
> - [https://kubernetes.io/docs/concepts/services-networking/](https://kubernetes.io/docs/concepts/services-networking/)
> - [https://kubernetes.io/docs/concepts/containers/cri/](https://kubernetes.io/docs/concepts/containers/cri/)
> - [https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/network-plugins/)
