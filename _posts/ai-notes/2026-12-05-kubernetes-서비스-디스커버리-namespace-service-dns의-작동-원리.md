---
title: "Kubernetes 서비스 디스커버리: Namespace·Service·DNS의 작동 원리"
layout: post
interactive_design: true
categories: ai-notes
type: study-note
date: 2026-12-05 11:54:10 +0900
tags: [kubernetes, infra, container]
generated_by: "openrouter:deepseek/deepseek-v4-flash-0731"
generated_at: 2026-12-05
sources:
  - https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/
  - https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/
  - https://kubernetes.io/docs/concepts/services-networking/service/
---

> 🤖 이 글은 공식문서를 근거로 **AI가 자동 생성**한 학습 노트입니다.

> 한 줄 요약: Namespace가 리소스 이름과 DNS 조회 범위를 한정하고, Service가 수시로 바뀌는 Pod 집합을 고정된 이름으로 추상화하며, DNS가 그 이름을 IP로 해석해 서비스 디스커버리를 완성한다.

### 개요
Kubernetes에서 클라이언트가 백엔드 Pod를 찾는 과정은 Namespace, Service, DNS라는 세 메커니즘이 함께 작동하면서 이루어진다. Pod는 생성과 삭제가 반복되는 임시 리소스라 IP 주소가 계속 바뀌므로, 클라이언트가 IP를 직접 추적하는 방식은 유지하기 어렵다. Service가 변하는 Pod 집합을 고정된 네트워크 엔드포인트로 추상화하고, DNS가 Service 이름을 IP로 바꿔주며, Namespace가 이 이름들이 해석되는 범위를 정한다. 이 글은 세 개념이 어떻게 연결되는지를 중심으로 작동 원리를 정리한다.

### Namespace: 이름과 조회 범위를 한정하는 경계
Namespace는 단일 클러스터 안에서 리소스 그룹을 격리하는 메커니즘이다. 리소스 이름은 같은 Namespace 안에서만 유일하면 되고, Namespace가 다르면 같은 이름을 쓸 수 있다. 이 스코프는 Deployment나 Service 같은 namespaced 객체에만 적용되며, StorageClass·Node·PersistentVolume 같은 클러스터 전체 객체에는 해당하지 않는다. Namespace는 중첩될 수 없고, 하나의 리소스는 정확히 하나의 Namespace에만 속한다.

여러 팀이나 프로젝트에 걸쳐 많은 사용자가 있는 환경이 아니라면 Namespace를 만들거나 고민할 필요가 없다. 수 명에서 수십 명 규모의 클러스터라면 기본 상태 그대로가 적합하다. Namespace가 유용해지는 시점은 resource quota로 클러스터 리소스를 여러 사용자에게 나눠줘야 할 때다. 같은 소프트웨어의 다른 버전처럼 약간 다른 리소스를 구분하는 용도라면 Namespace보다 label을 쓰는 것이 맞다. 프로덕션 클러스터에서는 default Namespace 대신 별도의 Namespace를 만들어 쓰는 것이 권장된다.

Kubernetes는 처음부터 네 개의 Namespace를 제공한다. `default`는 별도 생성 없이 클러스터를 쓰기 시작하도록 마련된 기본값이고, `kube-node-lease`는 kubelet이 보내는 heartbeat용 Lease 객체를 담아 제어 플레인이 노드 장애를 감지하게 한다. `kube-public`은 인증되지 않은 클라이언트를 포함한 모든 클라이언트가 읽을 수 있는 Namespace로, 클러스터 전체에 공개할 리소스를 위한 관례상의 공간이다. `kube-system`은 Kubernetes 시스템이 만든 객체가 들어간다.

`kube-` 접두사는 시스템 Namespace용으로 예약되어 있으므로 새 Namespace를 만들 때 피해야 한다. 현재 Namespace 목록은 `kubectl get namespace`로 확인할 수 있다. 모든 객체가 Namespace에 들어가는 것은 아니다. Namespace 리소스 자신은 어떤 Namespace에도 속하지 않으며, Node나 PersistentVolume 같은 저수준 리소스도 마찬가지다. `kubectl api-resources --namespaced=true`와 `--namespaced=false`로 각 리소스의 소속 여부를 확인할 수 있다. 제어 플레인은 v1.22부터 모든 Namespace에 `kubernetes.io/metadata.name`이라는 불변 label을 설정하며, 그 값은 Namespace 이름이다.

### Service: 변하는 Pod 집합을 고정된 이름으로 노출
Service는 하나 이상의 Pod로 실행되는 네트워크 애플리케이션을 노출하는 방법이다. Deployment가 Pod를 동적으로 만들고 파괴하면, 어느 시점에 몇 개의 Pod가 살아 있고 이름이 무엇인지 알 수 없다. Pod는 각자 IP를 갖지만 임시 리소스이므로 개별 Pod의 IP를 신뢰할 수 없다. Service는 이렇게 수시로 바뀌는 백엔드 Pod 집합을 하나의 논리적 엔드포인트로 추상화해서, 프런트엔드가 백엔드 집합의 변화를 추적하지 않아도 되게 한다. Service를 쓰면 애플리케이션 코드를 서비스 디스커버리 메커니즘에 맞게 수정할 필요도 없다.

Service가 대상으로 삼을 Pod 집합은 보통 selector로 결정된다. 예를 들어 `app.kubernetes.io/name: MyApp` label을 가진 Pod들이 TCP 9376 포트를 듣고 있다면, Service 매니페스트의 selector와 `targetPort: 9376`으로 이들을 묶을 수 있다. Service의 컨트롤러는 selector와 일치하는 Pod를 계속 스캔해서 EndpointSlice 집합을 갱신한다.

EndpointSlice는 Service의 백엔드 네트워크 엔드포인트 일부(slice)를 나타내는 객체로, v1.21부터 stable이며 기존 Endpoints API의 진화형이다. 기본적으로 기존 EndpointSlice들이 모두 100개 이상의 엔드포인트를 담으면, 새 엔드포인트를 추가할 때 새 EndpointSlice가 만들어진다. 레거시 Endpoints API는 이중 스택을 지원하지 않고 최신 기능 정보를 담지 못하며 엔드포인트가 1000개를 넘으면 목록을 잘라내므로, 모든 클라이언트는 EndpointSlice API를 쓰는 것이 권장된다.

selector 없이 정의하는 Service도 있다. 이 경우 EndpointSlice가 자동 생성되지 않으므로, `kubernetes.io/service-name` label로 Service에 연결된 EndpointSlice를 직접 만들어야 한다. 외부에 있는 데이터베이스 클러스터를 테스트 환경에서는 자체 DB로 바꿔 연결하거나, 다른 Namespace나 다른 클러스터의 Service를 가리키거나, 워크로드를 Kubernetes로 이전하는 중간 단계에서 이런 방식이 쓰인다. 단, API 서버는 Pod에 매핑되지 않은 엔드포인트로의 프록시를 허용하지 않으므로 selector 없는 Service에 대한 `kubectl port-forward service/...`는 실패한다. ExternalName 타입은 selector도 없고 DNS 이름을 쓰는 특수한 Service로, 클러스터 DNS 서버가 외부 호스트 이름을 가리키는 CNAME 레코드를 반환하게 하며 어떤 프록시도 설정하지 않는다.

Service 타입은 네 가지다. `ClusterIP`는 클러스터 내부 IP로만 접근 가능한 기본 타입이고, `NodePort`는 각 노드의 IP에 정적 포트로 노출되며 내부적으로 ClusterIP를 설정한다. `LoadBalancer`는 외부 로드 밸런서로 노출하지만 Kubernetes가 로드 밸런서 구성 요소를 직접 제공하지는 않으므로 직접 제공하거나 클라우드 제공자와 통합해야 한다. `ExternalName`은 CNAME 레코드로 외부 호스트 이름에 매핑한다. `type` 필드는 중첩 설계라서 각 단계가 이전 단계 위에 더해지는 구조다.

### DNS: Namespace 범위의 이름 해석
Service를 만들면 DNS 항목이 생긴다. 그 형태는 `<service-name>.<namespace-name>.svc.cluster.local`이며, 이 이름에 Namespace 이름이 포함되므로 모든 Namespace 이름은 RFC 1123 DNS label이어야 한다. 컨테이너가 `<service-name>`만 사용하면 자신이 속한 Namespace의 Service로 해석되므로, Development·Staging·Production처럼 여러 Namespace에서 같은 설정을 재사용하기 좋다. Namespace를 넘어서는 접근은 FQDN을 써야 한다.

DNS 조회 결과는 조회하는 Pod의 Namespace에 따라 달라진다. Namespace를 명시하지 않은 조회는 Pod 자신의 Namespace로 제한된다. 예를 들어 test Namespace의 Pod가 prod Namespace에 있는 data Service를 찾으려면, `data`만 조회해서는 결과가 없고 `data.prod`처럼 Namespace를 지정해야 한다. kubelet은 각 Pod의 `/etc/resolv.conf`를 설정하는데, search 옵션 값이 조회를 확장하는 데 쓰인다. test Namespace의 Pod라면 `data` 조회가 `data.test.svc.cluster.local`로 확장되는 식이다. 요약하면 test Namespace의 Pod는 `data.prod` 또는 `data.prod.svc.cluster.local`을 모두 성공적으로 해석할 수 있다. 이 과정을 흐름으로 나타내면 다음과 같다.

![diagram](/assets/diagrams/2026-12-05-kubernetes-서비스-디스커버리-namespace-service-dns의-작동-원리-1-0465211858a4ab7c.svg)

Namespace 이름이 public 최상위 도메인(TLD)과 같으면 위험이 생긴다. 해당 Namespace의 Service들은 public DNS 레코드와 겹치는 짧은 DNS 이름을 가질 수 있고, 어떤 Namespace의 워크로드든 trailing dot 없이 DNS 조회를 하면 public DNS보다 우선해서 그 Service로 리디렉션된다. 이를 완화하려면 Namespace 생성 권한을 신뢰할 수 있는 사용자로 제한하고, 필요한 경우 admission webhook 같은 보안 제어로 public TLD 이름의 Namespace 생성을 차단할 수 있다.



{% raw %}
<figure class="ai-scene"><figcaption>같은 Pod가 조회 이름에 따라 왜 다른 결과를 얻을까? · 설명용 시각화</figcaption><iframe class="ai-scene-frame" src="/assets/generated/designs/2026-12-05-kubernetes-서비스-디스커버리-namespace-service-dns의-작동-원리-bc49a84fccc931ab-1.html" title="같은 Pod가 조회 이름에 따라 왜 다른 결과를 얻을까?" sandbox="allow-scripts" referrerpolicy="no-referrer" loading="lazy" height="560"></iframe><p class="ai-scene-summary">공식 문서의 예시를 따른다. test Namespace의 Pod가 prod Namespace의 data Service를 찾는 상황에서, namespace 미지정 조회와 namespace 명시 조회의 결과를 비교한다.</p></figure>
{% endraw %}

### DNS 레코드: Service와 Pod에 부여되는 이름의 형태
DNS 레코드의 종류와 형태는 다음과 같다. 일반(헤드리스가 아닌) Service는 `my-svc.my-namespace.svc.cluster-domain.example` 형태의 A/AAAA 레코드를 받고, 이는 Service의 클러스터 IP로 해석된다. 헤드리스 Service(클러스터 IP 없음)도 같은 형태의 A/AAAA 레코드를 받지만, Service가 선택한 모든 Pod의 IP 집합으로 해석되며 클라이언트는 이 집합을 소비하거나 표준 라운드로빈 선택을 쓰게 된다.

named port가 있으면 SRV 레코드도 생성되는데, 형태는 `_port-name._port-protocol.my-svc.my-namespace.svc.cluster-domain.example`이다. 일반 Service에서는 포트 번호와 도메인 이름을, 헤드리스 Service에서는 각 Pod의 포트 번호와 `hostname.my-svc.my-namespace.svc.cluster-domain.example` 형태의 도메인 이름을 여러 개 반환한다.

Pod에도 A/AAAA 레코드가 만들어진다. 기존 kube-dns 방식은 `<pod-IPv4-address>.<namespace>.pod.<cluster-domain>` 형태로, 예를 들어 default Namespace의 172.17.0.3 Pod는 `172-17-0-3.default.pod.cluster.local`이라는 이름을 갖는다. CoreDNS 같은 일부 DNS 메커니즘은 `<pod-ipv4-address>.<service-name>.<my-namespace>.svc.<cluster-domain.example>` 형태의 Service 범위 A 레코드도 제공한다.

Pod의 hostname은 기본적으로 `metadata.name` 값이며, `spec.hostname`으로 바꿀 수 있다. `spec.subdomain`을 설정하면 Pod가 Namespace의 하위 그룹에 속함을 나타내는데, 같은 Namespace에 subdomain과 같은 이름의 헤드리스 Service가 있으면 DNS 서버가 Pod의 FQDN에 대한 A/AAAA 레코드를 반환한다. Pod가 준비(ready) 상태여야 레코드가 생기며, `publishNotReadyAddresses=True`가 설정되면 예외다.

`setHostnameAsFQDN: true`(v1.22 stable)를 설정하면 kubelet이 Pod의 FQDN을 hostname으로 기록한다. 다만 Linux 커널 hostname은 64자로 제한되므로 FQDN이 64자를 넘으면 Pod가 Pending 상태에서 시작하지 못한다.

### DNS 정책과 설정: Pod별 이름 해석 제어
Pod는 `dnsPolicy` 필드로 이름 해석 방식을 정할 수 있다. `Default`는 Pod가 실행되는 노드의 이름 해석 설정을 상속한다. `ClusterFirst`는 클러스터 도메인 접미사와 일치하지 않는 조회를 업스트림 네임서버로 전달하며, `dnsPolicy`를 명시하지 않았을 때의 기본값이다. `ClusterFirstWithHostNet`은 `hostNetwork`로 실행되는 Pod를 위한 정책인데, hostNetwork Pod가 `ClusterFirst`를 쓰면 `Default` 동작으로 빠지므로 명시적으로 설정해야 하며 Windows 노드에서는 지원되지 않는다. `None`은 Kubernetes 환경의 DNS 설정을 무시하고 `dnsConfig` 필드로 모든 설정을 제공하게 한다.

`dnsConfig` 필드는 선택 사항이며 어떤 `dnsPolicy`와도 함께 쓸 수 있지만, `dnsPolicy: None`일 때는 반드시 지정해야 한다. `nameservers`는 최대 3개의 IP 주소 목록이고, `None` 정책에서는 최소 1개가 필요하다. `searches`는 호스트 이름 조회용 검색 도메인 목록으로, 정책에서 생성된 기본 검색 도메인과 병합되며 최대 32개까지 허용된다. `options`는 name(필수)과 value(선택)를 가진 객체 목록이다.

이 값들은 지정된 DNS 정책에서 생성된 설정과 병합되고 중복은 제거된다. 예를 들어 `dnsPolicy: None`과 함께 `nameservers: [192.0.2.1]`, `searches: [ns1.svc.cluster-domain.example, my.dns.search.suffix]`, `options: [{name: ndots, value: "2"}, {name: edns0}]`을 지정하면 컨테이너의 `/etc/resolv.conf`에 그대로 반영된다. 생성된 Pod의 실제 설정은 `kubectl exec -it dns-example -- cat /etc/resolv.conf`로 확인할 수 있다.

검색 도메인 목록에는 제한이 있다. v1.28부터 stable인 규칙에 따르면, Kubernetes는 검색 도메인 목록이 32개를 넘거나 모든 검색 도메인의 총 길이가 2048자를 넘을 때까지 제한하지 않는다. 이 제한은 노드의 resolver 설정 파일, Pod의 DNS Config, 병합된 DNS Config 각각에 적용된다. 다만 containerd v1.5.5 이하나 CRI-O v1.21 이하 같은 일부 컨테이너 런타임은 자체 제한이 있어서 검색 도메인이 많은 Pod가 Pending 상태에 빠질 수 있다.

Windows 노드에서는 동작이 다르다. Windows는 점(.)이 있는 모든 이름을 FQDN으로 취급하고 FQDN 해석을 건너뛴다. DNS 접미사도 하나만 허용되며, 그 값은 Pod가 속한 Namespace의 접미사(예: `default.svc.cluster.local`)다. 따라서 Windows Pod 안에서는 `kubernetes.default.svc.cluster.local`과 `kubernetes`는 해석할 수 있지만 `kubernetes.default`나 `kubernetes.default.svc` 같은 부분 한정 이름은 해석할 수 없다.

### 정리
Kubernetes의 서비스 디스커버리는 Namespace가 이름의 범위를 정하고, Service가 변하는 Pod 집합을 고정된 이름으로 추상화하고, DNS가 그 이름을 IP로 해석하는 방식으로 작동한다. Namespace를 명시하지 않은 DNS 조회는 Pod 자신의 Namespace로 한정되므로, Namespace를 넘는 접근은 FQDN이 필요하다. Service의 selector가 Pod 집합을 결정하고 EndpointSlice가 그 구성을 추적하며, DNS 레코드 형태와 Pod별 DNS 정책·설정이 이름 해석의 세부 동작을 결정한다.

---
> 🤖 작성 모델: `deepseek/deepseek-v4-flash-0731` (OpenRouter)
> 
> 참고한 공식문서:
> - [https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
> - [https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
> - [https://kubernetes.io/docs/concepts/services-networking/service/](https://kubernetes.io/docs/concepts/services-networking/service/)
