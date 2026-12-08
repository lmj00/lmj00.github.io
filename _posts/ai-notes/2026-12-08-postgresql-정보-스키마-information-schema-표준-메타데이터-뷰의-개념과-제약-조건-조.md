---
title: "PostgreSQL 정보 스키마(Information Schema): 표준 메타데이터 뷰의 개념과 제약 조건 조회 주의점"
layout: post
interactive_design: true
categories: ai-notes
type: study-note
date: 2026-12-08 16:07:13 +0900
tags: [postgresql, db]
generated_by: "openrouter:deepseek/deepseek-v4-flash-0731"
generated_at: 2026-12-08
sources:
  - https://www.postgresql.org/docs/current/information-schema.html
  - https://www.postgresql.org/docs/10/information-schema.html
  - https://www.postgresql.org/docs/11/information-schema.html
---

> 🤖 이 글은 공식문서를 근거로 **AI가 자동 생성**한 학습 노트입니다.

> 한 줄 요약: 정보 스키마는 SQL 표준으로 정의된 뷰 집합으로, 현재 데이터베이스의 객체 정보를 이식 가능하고 안정적인 형태로 제공한다. PostgreSQL 고유 기능은 다루지 않으며, 제약 조건 뷰 조회에서는 중복 행이 반환될 수 있다.

### 개요
PostgreSQL에서 데이터베이스 객체의 메타데이터를 조회하는 표준적인 수단이 정보 스키마(information schema)다. 정보 스키마는 현재 데이터베이스에 정의된 객체들에 대한 정보를 담는 뷰들의 집합이다. 이 뷰들은 SQL 표준으로 정의되어 있어 이식 가능하고 안정적으로 유지될 것으로 기대할 수 있다. 이 점이 PostgreSQL 고유의 시스템 카탈로그와 대비된다.

### 정보 스키마와 시스템 카탈로그의 차이
정보 스키마와 시스템 카탈로그는 메타데이터를 제공한다는 목적은 같지만, 그 기준과 범위가 다르다.

| 구분 | 정보 스키마 | 시스템 카탈로그 |
|---|---|---|
| 정의 기준 | SQL 표준 | PostgreSQL 고유 |
| 설계 배경 | 이식성과 안정성 | 구현 관심사 반영 |
| PostgreSQL 고유 기능 정보 | 포함하지 않음 | 포함 |

정보 스키마 뷰는 PostgreSQL 고유 기능에 대한 정보를 포함하지 않는다. PostgreSQL 고유 기능을 조회해야 한다면 시스템 카탈로그나 다른 PostgreSQL 전용 뷰를 질의해야 한다. 따라서 표준적인 메타데이터가 필요할 때는 정보 스키마를, PostgreSQL 고유의 세부 정보가 필요할 때는 시스템 카탈로그를 선택하는 것이 기본 기준이 된다.

### 제약 조건 조회 시 중복 행 문제
제약 조건 정보를 조회할 때 표준을 따르는 쿼리가 한 행을 기대했는데 여러 행을 반환하는 일이 발생할 수 있다. SQL 표준은 제약 조건 이름이 스키마 내에서 유일해야 한다고 요구하지만, PostgreSQL은 이 제한을 강제하지 않기 때문이다. PostgreSQL이 자동 생성한 제약 조건 이름은 같은 스키마 안에서 중복을 피하지만, 사용자가 직접 중복된 이름을 지정할 수 있다.

이 문제가 나타나는 뷰와 그렇지 않은 뷰를 구분해서 기억할 필요가 있다.

| 구분 | 해당 뷰 |
|---|---|
| 중복 행 구분 수단이 없는 뷰 | `check_constraint_routine_usage`, `check_constraints`, `domain_constraints`, `referential_constraints` |
| 테이블 이름으로 중복 행을 구분할 수 있는 뷰 | `constraint_column_usage`, `constraint_table_usage`, `table_constraints` |

후자의 뷰들도 비슷한 중복 문제가 있을 수 있지만, 결과에 테이블 이름이 포함되어 중복 행을 구분하는 데 도움을 준다.



{% raw %}
<figure class="ai-scene"><figcaption>같은 제약 조건 이름인데 뷰에 따라 중복 행이 왜 다르게 보일까? · 설명용 시각화</figcaption><iframe class="ai-scene-frame" src="/assets/generated/designs/2026-12-08-postgresql-정보-스키마-information-schema-표준-메타데이터-뷰의-개념과-제약-조건-조-ef16fcbfc2e9cd50-1.html" title="같은 제약 조건 이름인데 뷰에 따라 중복 행이 왜 다르게 보일까?" sandbox="allow-scripts" referrerpolicy="no-referrer" loading="lazy" height="560"></iframe><p class="ai-scene-summary">설명용 예시: shop 스키마의 orders, items 두 테이블에 사용자가 같은 이름 positive_price CHECK 제약을 지정했다고 가정한다. PostgreSQL은 제약 조건 이름의 스키마 내 유일성을 강제하지 않으므로 한 행을 기대한 쿼리가 두 행을 반환한다. check_constraints 계열은 테이블 이름이 없어 구분이 어렵고, table_constraints 계열은 table_name으로 구분할 수 있다.</p></figure>
{% endraw %}

### 정리
정보 스키마는 SQL 표준 기반의 뷰 집합으로, 현재 데이터베이스의 객체 정보를 이식 가능하고 안정적인 형태로 제공한다. PostgreSQL 고유 기능의 메타데이터가 필요하면 시스템 카탈로그를 사용해야 한다. 제약 조건 관련 뷰를 질의할 때는 PostgreSQL이 제약 조건 이름의 스키마 내 유일성을 강제하지 않으므로 중복 행이 반환될 수 있음을 염두에 두어야 한다.

---
> 🤖 작성 모델: `deepseek/deepseek-v4-flash-0731` (OpenRouter)
> 
> 참고한 공식문서:
> - [https://www.postgresql.org/docs/current/information-schema.html](https://www.postgresql.org/docs/current/information-schema.html)
> - [https://www.postgresql.org/docs/10/information-schema.html](https://www.postgresql.org/docs/10/information-schema.html)
> - [https://www.postgresql.org/docs/11/information-schema.html](https://www.postgresql.org/docs/11/information-schema.html)
