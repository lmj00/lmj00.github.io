---
title: "RabbitMQ Exchange: 메시지 라우팅의 핵심 개념과 동작 원리"
layout: post
interactive_design: true
categories: ai-notes
type: study-note
date: 2026-12-01 18:51:51 +0900
tags: [rabbitmq]
generated_by: "openrouter:deepseek/deepseek-v4-flash-0731"
generated_at: 2026-12-01
sources:
  - https://www.rabbitmq.com/docs/exchanges
  - https://www.rabbitmq.com/client-libraries/jms-client
  - https://www.rabbitmq.com/tutorials
---

> 🤖 이 글은 공식문서를 근거로 **AI가 자동 생성**한 학습 노트입니다.

> 한 줄 요약: AMQP 0-9-1에서 exchange는 publisher가 게시한 메시지를 바인딩 규칙에 따라 큐·스트림·다른 exchange로 라우팅하는 엔티티이며, exchange 타입과 바인딩 속성이 라우팅 로직을 결정한다.

### 개요
AMQP 0-9-1에서 publisher는 큐에 직접 메시지를 넣지 않고 exchange에 게시하며, exchange가 메시지를 하나 이상의 큐·스트림·다른 exchange로 라우팅한다. exchange의 타입과 바인딩 속성이 라우팅 로직을 구현하며, 큐나 스트림처럼 애플리케이션이 클라이언트 라이브러리로 선언하는 토폴로지 요소다. publisher와 큐 사이의 라우팅 계층이라는 점을 이해하는 것이 RabbitMQ 메시지 흐름을 파악하는 출발점이다.

### Exchange의 기본 개념: 가상 호스트, 이름, 라우팅 테이블
모든 exchange는 다른 토폴로지 요소와 마찬가지로 하나의 가상 호스트에 속한다. 시스템 exchange조차 기본 가상 호스트에만 존재한다. 가상 호스트가 생성되면 여러 사전 선언된 exchange가 자동으로 생성되는데, AMQP 0-9-1 스펙에 따르면 기본 exchange와 타입별 `amq.*` exchange(예: `amq.fanout`, `amq.topic`)가 포함된다.

모든 exchange는 이름을 가져야 한다. 기본 exchange는 게시 대상으로 지정할 때 빈 문자열(`""`)을 이름으로 사용하는 특수한 exchange다. 권한 관리 같은 다른 맥락에서는 `"amq.default"`로 참조할 수 있지만, 메시지 게시 시에는 이 이름을 쓸 수 없다.

선언된 직후의 exchange는 아무 큐나 스트림도 인식하지 못하는 **빈 라우팅 테이블**이다. 라우팅 규칙을 채우려면 큐·스트림·다른 exchange를 exchange에 바인딩해야 한다. 바인딩은 메시지가 거치는 중간 단계가 아니라 exchange에 설정되는 라우팅 규칙이며, 애플리케이션이 exchange와 대상 사이에 바인딩을 만들어야 라우팅이 시작된다.

### Exchange 타입별 라우팅 방식
RabbitMQ는 여러 exchange 타입을 기본 제공하며, 플러그인으로 추가 타입을 제공할 수도 있다. exchange 타입이 라우팅 기준을 결정하므로, 주요 타입별 동작을 비교하면 다음과 같다.

| 타입 | 라우팅 기준 | 동작 방식 |
|---|---|---|
| Fanout | 없음 | 게시된 메시지 사본을 바인딩된 모든 대상에 라우팅하고 라우팅 키는 완전히 무시한다 |
| Direct | 라우팅 키 정확 일치 | 바인딩 라우팅 키와 정확히 같은 키만 매치한다 |
| Topic | 패턴 매칭 | 라우팅 키를 `.`로 분리해 `*`, `#` 와일드카드로 매치한다 |
| Default | 큐 이름 | 큐 이름을 라우팅 키로 자동 바인딩되는 내장 direct exchange다 |

#### Topic
Topic exchange는 메시지 라우팅 키를 바인딩 시점에 지정한 라우팅(바인딩) 키 패턴과 매칭한다. 라우팅을 위해 키는 `.`로 세그먼트로 분리되며, `*`는 정확히 한 세그먼트, `#`는 0개 이상(여러 개 포함)의 세그먼트를 의미한다.

예를 들어:
- 바인딩 패턴 `"regions.na.cities.*"`는 `"regions.na.cities.toronto"`와 `"regions.na.cities.newyork"`는 매치하지만 `"regions.na.cities"`는 매치하지 않는다. `*`가 정확히 한 세그먼트만 매치하기 때문이다.
- 바인딩 패턴 `"audit.events.#"`는 `"audit.events"`, `"audit.events.users.signup"`, `"audit.events.orders.placed"`를 매치하지만, 두 번째 세그먼트가 일치하지 않으므로 `"audit.users"`는 매치하지 않는다.
- 바인딩 패턴 `"#"`는 모든 라우팅 키를 매치하므로, 해당 패턴을 쓰는 바인딩에 대해서는 topic exchange가 fanout처럼 동작한다.

#### Default exchange
기본 exchange는 여러 특수 속성을 가진 direct exchange다.
- 항상 존재한다(사전 선언됨).
- AMQP 0-9-1 클라이언트에게 이름은 빈 문자열(`""`)이다.
- 큐가 선언되면 RabbitMQ가 그 큐를 큐 이름을 라우팅 키로 해서 기본 exchange에 자동 바인딩한다.

이 메커니즘 덕분에 AMQP 0-9-1 애플리케이션은 내부적으로 direct exchange가 개입함에도 큐 이름만으로 큐에 "직접" 게시할 수 있다. 기본 exchange는 이런 특수 속성 때문에 사용되는 것이며, 애플리케이션이 바인딩을 명시적으로 만드는 "일반" exchange로 쓰는 것은 의도된 용도가 아니다. 커스텀 토폴로지가 필요한 경우 별도의 direct exchange를 선언해 사용하는 것이 권장된다.

#### 기타 타입
RabbitMQ는 위 타입 외에도 Local Random, Modulus Hash, JMS Topic, Consistent Hashing, Random, Recent history, Headers 등 다양한 exchange 타입을 제공한다. JMS Topic exchange는 RabbitMQ JMS 클라이언트의 특정 JMS 기능을 구현하기 위해 도입됐다. exchange 타입은 플러그인으로도 제공될 수 있다.



{% raw %}
<figure class="ai-scene"><figcaption>Topic exchange: * 와일드카드 매칭 · 설명용 시각화</figcaption><iframe class="ai-scene-frame" src="/assets/generated/designs/2026-12-01-rabbitmq-exchange-메시지-라우팅의-핵심-개념과-동작-원리-c8d55936d4ff4e93-1.html" title="Topic exchange: * 와일드카드 매칭" sandbox="allow-scripts" referrerpolicy="no-referrer" loading="lazy" height="560"></iframe><p class="ai-scene-summary">topic exchange는 라우팅 키를 `.`로 세그먼트로 나누고, 바인딩 패턴의 `*`는 정확히 한 세그먼트만 매치한다. 같은 바인딩 패턴 regions.na.cities.*에 서로 다른 라우팅 키를 보내 매치 여부를 비교한다.</p></figure>
{% endraw %}

### 바인딩과 exchange 속성
#### 바인딩의 속성과 내구성
바인딩은 exchange에 라우팅 규칙을 추가하는 연결이다. 바인딩은 다음 속성을 가진다.
- Source name: 바인딩이 추가되는 exchange의 이름
- Destination name: 대상 큐·스트림·다른 exchange의 이름
- Destination type: 큐와 스트림은 `queue`, exchange-to-exchange 바인딩은 `exchange`
- 선택적 인자 맵: headers exchange 같은 특정 exchange 타입이 사용할 수 있는 인자

바인딩의 내구성은 소스와 대상에서 상속된다. 따라서 바인딩은 완전 내구성(exchange와 대상 모두 내구성), 반내구성(exchange는 내구성, 대상은 일시적), 완전 일시적(exchange와 대상 모두 일시적) 세 가지가 가능하다. 반내구성과 완전 일시적 바인딩 지원은 향후 제거될 예정이다.

비복제 클래식 큐를 호스팅하는 노드가 중지되면 그 노드의 모든 일시적 큐와 반내구성 바인딩이 제거된다. 대규모 토폴로지에서는 이 과정이 시간이 걸리고, 노드 복귀 후 애플리케이션 재연결 시 바인딩이 제거·재추가되면서 일관성 없는 바인딩 상태와 혼란스러운 라우팅 동작이 발생할 수 있다. 이를 피하려면 내구성 큐(복제 여부와 무관)에 짧은 TTL을 두거나 스트림을 사용하고, 일시적 큐 사용은 기본 exchange를 통한 게시 같은 경우로 제한하는 것이 권장된다.

#### exchange의 내구성과 자동 삭제
exchange는 큐와 마찬가지로 내구성 또는 일시적 속성으로 선언할 수 있지만, 일시적 exchange는 실제로 거의 사용되지 않는다. 내구성 exchange를 권장하는 이유는 일시적·클라이언트별 상태를 가진 애플리케이션은 커스텀 exchange 대신 `amq.topic` 같은 사전 선언 exchange에 의존하는 경우가 많고, 4.x 시리즈에서 Khepri가 유일한 메타데이터 저장소가 되면 일시적(비내구성) 엔티티 지원이 제거될 예정이기 때문이다.

자동 삭제 exchange는 마지막 바인딩이 제거될 때 삭제된다. 이 메커니즘은 최소 하나의 바인딩이 존재해야 동작하며, 한 번도 바인딩된 적 없는 exchange는 삭제되지 않는다.

#### 선택적 인자와 우선순위
선택적 exchange 인자는 AMQP 0-9-1 프로토콜의 필드 이름 때문에 "x-arguments"라고도 불리며, 클라이언트가 exchange 선언 시 제공하는 임의 키/값 맵이다. alternate exchange나 headers exchange 같은 기능과 타입이 이 맵을 사용한다. 이 인자는 정책(policy)으로도 설정할 수 있다.

선택적 인자를 설정하는 방법은 두 가지다.
- 정책으로 exchange 그룹에 적용(권장): 더 유연하고 비침투적이며 애플리케이션 수정·재배포가 필요 없다.
- 선언 시점에 exchange별로 클라이언트가 직접 제공: 일부 인자는 동적으로 변경할 수 없어 선언 시점에 알아야 하므로 클라이언트로만 제공해야 한다. 다만 이런 제약은 주로 큐와 스트림에 적용되며 exchange에는 거의 해당하지 않는다.

같은 키가 클라이언트 제공 x-arguments와 정책 양쪽에 있으면 클라이언트 제공 값이 우선한다. 단, operator policy가 사용되면 클라이언트 값과 사용자 정책 값보다 operator policy가 우선한다. 숫자 값의 경우 둘 중 낮은 값이 사용되며, 애플리케이션이 더 낮은 값을 쓰는 것은 허용되지만 operator policy에 정의된 값보다 높은 값은 쓸 수 없다. operator policy는 리소스 사용(예: 최대 디스크 공간)과 관련된 애플리케이션 제어 파라미터에 가드레일을 도입하는 용도로 쓰인다.

### 고급 라우팅: E2E, Alternate, 시스템 Exchange
#### Exchange-to-Exchange 바인딩
RabbitMQ의 AMQP 0-9-1 확장인 exchange-to-exchange 바인딩(E2E)을 통해 큐와 스트림뿐 아니라 exchange를 다른 exchange에 바인딩할 수 있다. 애플리케이션은 소스 exchange에 게시하고, 소스 exchange가 메시지를 대상 exchange로 라우팅한다.

E2E 바인딩이 있는 소스 exchange에 게시된 메시지는 효율성을 위해 소스와 모든 대상 exchange의 전체 바인딩 집합으로 한 번만 라우팅된다. 즉, E2E 바인딩은 메시지를 재게시하는 것이 아니라 소스와 대상 exchange의 타입을 모두 존중하는 라우팅 확장이다. 그 결과 대상 exchange의 인바운드 메시지 레이트 메트릭은 갱신되지 않지만, 소스든 대상이든 exchange에 바인딩된 대상 큐와 스트림의 메트릭은 갱신된다.

#### Alternate Exchange
적합한 바인딩이 없어 메시지를 라우팅하지 못한 exchange가 라우팅을 다른 exchange에 위임할 수 있게 하는 기능이 alternate exchange다. 토폴로지 마이그레이션이나 라우팅 불가 메시지 수집에 유용하다.

#### 시스템 Exchange
RabbitMQ는 로깅과 감사 목적의 내장 exchange를 제공한다.
- `amq.rabbitmq.log`: 옵트인 로깅 기능에 사용되는 시스템 토픽 exchange
- `amq.rabbitmq.event`: 내장 플러그인이 제공하며 내부 이벤트 메커니즘에 사용되는 시스템 토픽 exchange
- `amq.rabbitmq.trace`: 메시지 추적 메커니즘에 사용

이 중 로그와 이벤트 exchange 덕분에 AMQP 0-9-1 클라이언트 라이브러리만으로 커스텀 로그 수집·감사 애플리케이션을 개발할 수 있다.

### 정리
exchange는 AMQP 0-9-1 라우팅 구조의 중심에 있는 엔티티다. exchange 타입이 라우팅 기준을 결정하고, 바인딩이 라우팅 규칙을 채우며, 이 둘의 조합으로 메시지가 큐·스트림·다른 exchange로 전달된다. RabbitMQ는 fanout·direct·topic·기본 exchange를 포함한 여러 타입을 제공하고, E2E 바인딩과 alternate exchange로 라우팅을 확장할 수 있다. exchange를 설계할 때는 내구성·자동 삭제·선택적 인자의 우선순위 규칙을 이해하고, 일시적 엔티티가 제거될 때 생기는 바인딩 불일치 위험을 고려해 내구성 있는 토폴로지를 구성하는 것이 중요하다.

---
> 🤖 작성 모델: `deepseek/deepseek-v4-flash-0731` (OpenRouter)
> 
> 참고한 공식문서:
> - [https://www.rabbitmq.com/docs/exchanges](https://www.rabbitmq.com/docs/exchanges)
> - [https://www.rabbitmq.com/client-libraries/jms-client](https://www.rabbitmq.com/client-libraries/jms-client)
> - [https://www.rabbitmq.com/tutorials](https://www.rabbitmq.com/tutorials)
