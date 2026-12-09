---
title: "PostgreSQL 복합 타입(Composite Type) 선언 이해하기"
layout: post
interactive_design: true
categories: ai-notes
type: study-note
date: 2026-12-09 14:25:15 +0900
tags: [postgresql, db]
generated_by: "openrouter:deepseek/deepseek-v4-flash-0731"
generated_at: 2026-12-09
sources:
  - https://www.postgresql.org/docs/current/rowtypes.html
  - https://www.postgresql.org/docs/16/rowtypes.html
  - https://www.postgresql.org/docs/current/glossary.html
---

> 🤖 이 글은 공식문서를 근거로 **AI가 자동 생성**한 학습 노트입니다.

> 한 줄 요약: 복합 타입은 필드 이름과 데이터 타입의 목록으로 행 구조를 표현하는 타입이며, `CREATE TYPE ... AS (...)`로 직접 선언하거나 테이블 생성 시 행 타입으로 자동 생성된다.

### 개요
복합 타입(composite type)은 행(row)이나 레코드의 구조를 나타내는 타입이다. 본질적으로는 필드 이름과 각 필드의 데이터 타입을 나열한 목록일 뿐이다. PostgreSQL은 복합 타입을 단순 타입과 거의 같은 방식으로 사용할 수 있게 해 주며, 예를 들어 테이블의 한 컬럼을 복합 타입으로 선언하는 것도 가능하다. 복합 타입의 선언 방식을 이해하면 테이블의 행 타입이 실제로 어떻게 다뤄지는지, 그리고 함수나 쿼리에서 행 단위 값을 다루는 구조를 더 정확히 파악할 수 있다.

### 복합 타입 선언
복합 타입은 `CREATE TYPE` 명령으로 선언한다. 선언 문법 자체는 `CREATE TABLE`과 비슷하지만, 필드 이름과 데이터 타입만 지정할 수 있고 제약 조건(예: `NOT NULL`)은 포함할 수 없다.

```sql
CREATE TYPE complex AS (
    r double precision,
    i double precision
);

CREATE TYPE inventory_item AS (
    name        text,
    supplier_id integer,
    price       numeric
);
```

여기서 `AS` 키워드는 필수다. `AS`가 없으면 시스템이 이 명령을 다른 종류의 `CREATE TYPE` 명령으로 해석하므로, 이상한 문법 오류가 발생한다.

### 선언한 타입의 활용
선언된 복합 타입은 단순 타입과 비슷한 방식으로 여러 곳에 사용된다.

테이블의 컬럼 타입으로 사용할 수 있다.

```sql
CREATE TABLE on_hand (
    item  inventory_item,
    count integer
);

INSERT INTO on_hand VALUES (ROW('fuzzy dice', 42, 1.99), 1000);
```

함수의 인자나 반환 타입으로도 사용할 수 있다.

```sql
CREATE FUNCTION price_extension(inventory_item, integer) RETURNS numeric
AS 'SELECT $1.price * $2' LANGUAGE SQL;

SELECT price_extension(item, 10) FROM on_hand;
```

이 예시의 `$1.price`처럼 복합 타입 값의 필드에는 점 표기법으로 접근한다는 점도 함께 확인할 수 있다.

### 테이블 생성 시 자동 생성되는 행 타입
테이블을 생성할 때마다 그 테이블과 같은 이름의 복합 타입이 자동으로 생성되며, 이 타입이 테이블의 행 타입을 표현한다. 예를 들어 아래처럼 테이블을 만들면:

```sql
CREATE TABLE inventory_item (
    name        text,
    supplier_id integer REFERENCES suppliers,
    price       numeric CHECK (price > 0)
);
```

앞서 `CREATE TYPE`으로 만든 것과 같은 `inventory_item` 복합 타입이 부산물(byproduct)로 생기고, 동일하게 사용할 수 있다. 즉 복합 타입을 얻는 경로는 직접 선언과 테이블 생성이라는 두 가지가 있다.

![diagram](/assets/diagrams/2026-12-09-postgresql-복합-타입-composite-type-선언-이해하기-1-7d2706b63036b8f4.svg)

#### 제약 조건이 적용되지 않는 제한
다만 중요한 제한이 있다. 복합 타입 자체에는 제약 조건이 연결되어 있지 않으므로, 테이블 정의에 포함된 제약 조건(`REFERENCES`, `CHECK` 등)은 테이블 밖에서 복합 타입 값으로 사용될 때 적용되지 않는다. 즉 테이블 내부에서는 제약이 지켜지지만, 그 복합 타입 값을 다른 곳에서 사용하면 제약이 없는 값으로 취급된다.

이를 우회하려면 복합 타입 위에 도메인(domain)을 만들고, 원하는 제약을 도메인의 `CHECK` 제약으로 적용하면 된다. 도메인은 다른 기반 타입 위에 정의되는 사용자 정의 타입으로, 허용되는 값의 집합을 제한할 수 있다는 점을 제외하면 기반 타입과 동일하게 동작한다.



{% raw %}
<figure class="ai-scene"><figcaption>같은 복합 값인데 테이블 안과 밖에서 제약 적용이 왜 다른가? · 설명용 시각화</figcaption><iframe class="ai-scene-frame" src="/assets/generated/designs/2026-12-09-postgresql-복합-타입-composite-type-선언-이해하기-99b05b2e8bb32e32-1.html" title="같은 복합 값인데 테이블 안과 밖에서 제약 적용이 왜 다른가?" sandbox="allow-scripts" referrerpolicy="no-referrer" loading="lazy" height="560"></iframe><p class="ai-scene-summary">설명용 값: 원문 예시의 price를 CHECK 위반 값 -5로 바꾸었다. CHECK (price &gt; 0)은 테이블 안에서만 적용되고, 복합 타입 값으로 테이블 밖에서 쓰면 적용되지 않는다. 우회하려면 복합 타입 위에 도메인을 만들어 CHECK를 적용한다.</p></figure>
{% endraw %}

### 정리
복합 타입은 필드 이름과 데이터 타입의 목록으로 행 구조를 표현하는 사용자 정의 타입이다. `CREATE TYPE 이름 AS (필드 정의...)` 문법으로 직접 선언하며, `AS` 키워드를 반드시 붙여야 하고 제약 조건은 담을 수 없다. 테이블을 생성하면 같은 이름의 복합 타입이 행 타입으로 자동 생성되어 동일하게 사용 가능하다. 다만 복합 타입에는 제약 조건이 포함되지 않으므로, 테이블 밖에서도 제약을 유지하려면 복합 타입 위에 도메인을 만들어 `CHECK` 제약을 적용해야 한다.

---
> 🤖 작성 모델: `deepseek/deepseek-v4-flash-0731` (OpenRouter)
> 
> 참고한 공식문서:
> - [https://www.postgresql.org/docs/current/rowtypes.html](https://www.postgresql.org/docs/current/rowtypes.html)
> - [https://www.postgresql.org/docs/16/rowtypes.html](https://www.postgresql.org/docs/16/rowtypes.html)
> - [https://www.postgresql.org/docs/current/glossary.html](https://www.postgresql.org/docs/current/glossary.html)
