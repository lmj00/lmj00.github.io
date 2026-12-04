---
title: "PostgreSQL 시스템 뷰 개요: Table 53.1과 대표 뷰의 구조"
layout: post
interactive_design: true
categories: ai-notes
type: study-note
date: 2026-12-04 19:34:41 +0900
tags: [postgresql, db]
generated_by: "openrouter:deepseek/deepseek-v4-flash-0731"
generated_at: 2026-12-04
sources:
  - https://www.postgresql.org/docs/current/views-overview.html
  - https://www.postgresql.org/docs/current/view-pg-publication-tables.html
  - https://www.postgresql.org/docs/current/view-pg-tables.html
---

> 🤖 이 글은 공식문서를 근거로 **AI가 자동 생성**한 학습 노트입니다.

> 한 줄 요약: PostgreSQL 시스템 뷰는 카탈로그와 런타임 상태를 읽기 전용으로 조회하는 창이며, Table 53.1이 그 전체 목록을 제공한다. 개별 뷰는 카탈로그 컬럼을 그대로 노출하거나, 게시 정의를 확장하는 방식으로 동작한다.

### 개요
PostgreSQL 문서 53장 "System Views"는 데이터베이스 내부의 카탈로그 정보와 런타임 상태를 SQL로 조회할 수 있는 시스템 뷰들을 다룬다. 53.1절 "Overview"는 이 장의 서문으로, Table 53.1에 시스템 뷰 전체 목록과 각 뷰의 목적을 정리해 둔다. 특별한 언급이 없는 한 이 장에서 설명하는 모든 뷰는 읽기 전용이다.

### Table 53.1: 시스템 뷰 전체 목록
Table 53.1을 보면 모든 시스템 뷰가 `pg_` 접두사로 시작하며, 각 뷰는 잠금, 인덱스, 역할, 설정값, 플래너 통계, 복제, 대기 이벤트처럼 하나의 관심사를 담당한다. 다음 표는 원문의 목록을 정리한 것이다.

| 뷰 이름 | 목적 |
|---|---|
| `pg_aios` | 사용 중인 비동기 IO 핸들 |
| `pg_available_extensions` | 사용 가능한 확장 |
| `pg_available_extension_versions` | 사용 가능한 확장 버전 |
| `pg_backend_memory_contexts` | 백엔드 메모리 컨텍스트 |
| `pg_config` | 컴파일 타임 구성 파라미터 |
| `pg_cursors` | 열린 커서 |
| `pg_dsm_registry_allocations` | DSM 레지스트리에 추적되는 공유 메모리 할당 |
| `pg_file_settings` | 구성 파일 내용 요약 |
| `pg_group` | 데이터베이스 사용자 그룹 |
| `pg_hba_file_rules` | 클라이언트 인증 구성 파일 내용 요약 |
| `pg_ident_file_mappings` | 클라이언트 사용자 이름 매핑 구성 파일 내용 요약 |
| `pg_indexes` | 인덱스 |
| `pg_locks` | 현재 보유 중이거나 대기 중인 잠금 |
| `pg_matviews` | 구체화된 뷰 |
| `pg_policies` | 정책 |
| `pg_prepared_statements` | 준비된 문 |
| `pg_prepared_xacts` | 준비된 트랜잭션 |
| `pg_publication_sequences` | 게시와 관련 시퀀스의 정보 |
| `pg_publication_tables` | 게시와 관련 테이블의 정보 |
| `pg_replication_origin_status` | 복제 진행 상황을 포함한 복제 원본 정보 |
| `pg_replication_slots` | 복제 슬롯 정보 |
| `pg_roles` | 데이터베이스 역할 |
| `pg_rules` | 규칙 |
| `pg_seclabels` | 보안 레이블 |
| `pg_sequences` | 시퀀스 |
| `pg_settings` | 파라미터 설정 |
| `pg_shadow` | 데이터베이스 사용자 |
| `pg_shmem_allocations` | 공유 메모리 할당 |
| `pg_shmem_allocations_numa` | 공유 메모리 할당의 NUMA 노드 매핑 |
| `pg_stats` | 플래너 통계 |
| `pg_stats_ext` | 확장 플래너 통계 |
| `pg_stats_ext_exprs` | 표현식에 대한 확장 플래너 통계 |
| `pg_tables` | 테이블 |
| `pg_timezone_abbrevs` | 시간대 약어 |
| `pg_timezone_names` | 시간대 이름 |
| `pg_user` | 데이터베이스 사용자 |
| `pg_user_mappings` | 사용자 매핑 |
| `pg_views` | 뷰 |
| `pg_wait_events` | 대기 이벤트 |

이 목록만으로는 각 뷰가 정확히 어떤 컬럼을 제공하는지 알 수 없다. 개별 뷰의 상세 문서는 53.2절부터 이어지며, 각 뷰의 컬럼과 타입, 그리고 컬럼이 참조하는 카탈로그를 설명한다.

### 개별 뷰가 카탈로그를 감싸는 방식: `pg_tables`
`pg_tables`는 데이터베이스의 각 테이블에 대한 유용한 정보를 제공하는 뷰다. 컬럼 구성은 다음과 같다.

| 컬럼 | 타입 | 설명 |
|---|---|---|
| `schemaname` | `name` | 테이블이 포함된 스키마 이름 (`pg_namespace.nspname` 참조) |
| `tablename` | `name` | 테이블 이름 (`pg_class.relname` 참조) |
| `tableowner` | `name` | 테이블 소유자 이름 (`pg_authid.rolname` 참조) |
| `tablespace` | `name` | 테이블이 포함된 테이블스페이스 이름. 데이터베이스 기본값을 쓰면 null (`pg_tablespace.spcname` 참조) |
| `hasindexes` | `bool` | 테이블이 인덱스를 가지고 있거나 최근에 가졌으면 true (`pg_class.relhasindex` 참조) |
| `hasrules` | `bool` | 테이블이 규칙을 가지고 있거나 한때 가졌으면 true (`pg_class.relhasrules` 참조) |
| `hastriggers` | `bool` | 테이블이 트리거를 가지고 있거나 한때 가졌으면 true (`pg_class.relhastriggers` 참조) |
| `rowsecurity` | `bool` | 테이블에 행 보안이 활성화되어 있으면 true (`pg_class.relrowsecurity` 참조) |

이 뷰의 bool 컬럼들은 현재 상태뿐 아니라 "최근에 가졌던" 이력까지 반영한다. 예를 들어 인덱스를 모두 삭제해도 최근에 가진 적이 있다면 `hasindexes`는 true일 수 있다. 컬럼별 참조 대상이 문서에 명시되어 있으므로, `pg_tables`는 `pg_namespace`, `pg_class`, `pg_authid`, `pg_tablespace` 등 카탈로그의 관련 정보를 읽기 편한 형태로 재구성한 뷰임을 알 수 있다.

### 뷰가 카탈로그를 확장하는 방식: `pg_publication_tables`
모든 시스템 뷰가 단순히 카탈로그 컬럼을 노출하는 것은 아니다. `pg_publication_tables`는 게시(publication)와 게시가 포함하는 테이블 정보 사이의 매핑을 제공한다.

| 컬럼 | 타입 | 설명 |
|---|---|---|
| `pubname` | `name` | 게시 이름 (`pg_publication.pubname` 참조) |
| `schemaname` | `name` | 테이블이 포함된 스키마 이름 (`pg_namespace.nspname` 참조) |
| `tablename` | `name` | 테이블 이름 (`pg_class.relname` 참조) |
| `attnames` | `name[]` | 게시에 포함된 테이블 컬럼 이름. 사용자가 컬럼 목록을 지정하지 않으면 테이블의 모든 컬럼을 담는다 (`pg_attribute.attname` 참조) |
| `rowfilter` | `text` | 테이블의 게시 자격 조건(qualifying condition) 표현식 |

이 뷰의 핵심은 밑바탕 카탈로그인 `pg_publication_rel`과의 차이에 있다. `pg_publication_rel`은 게시에 명시적으로 등록된 테이블만 담지만, `pg_publication_tables`는 `FOR ALL TABLES`나 `FOR TABLES IN SCHEMA`로 정의된 게시를 확장해서, 그런 게시에 대해서는 자격을 갖춘 각 테이블마다 행을 하나씩 만들어 낸다. 따라서 게시가 모든 테이블이나 특정 스키마를 대상으로 하더라도, 실제로 게시되는 테이블 목록을 이 뷰 하나로 조회할 수 있다. `attnames`는 사용자가 컬럼 목록을 지정하지 않은 테이블에 대해 모든 컬럼을 담으며, `rowfilter`는 테이블의 게시 자격 조건 표현식을 담는다.



{% raw %}
<figure class="ai-scene"><figcaption>같은 FOR ALL TABLES 게시를 카탈로그와 뷰로 조회하면 결과 행 수가 왜 다른가? · 설명용 시각화</figcaption><iframe class="ai-scene-frame" src="/assets/generated/designs/2026-12-04-postgresql-시스템-뷰-개요-table-53-1과-대표-뷰의-구조-bf25790aa8b4b81c-1.html" title="같은 FOR ALL TABLES 게시를 카탈로그와 뷰로 조회하면 결과 행 수가 왜 다른가?" sandbox="allow-scripts" referrerpolicy="no-referrer" loading="lazy" height="560"></iframe><p class="ai-scene-summary">같은 게시 정의(pub_all = FOR ALL TABLES)를 pg_publication_rel 카탈로그와 pg_publication_tables 뷰로 각각 조회한다. 테이블 이름(orders, customers, inventory)은 설명용 예시다.</p></figure>
{% endraw %}

### 정리
PostgreSQL 시스템 뷰는 카탈로그와 런타임 상태를 읽기 전용으로 바라보는 표준 창구이며, Table 53.1이 그 전체 목록을 한눈에 보여준다. 개별 뷰는 `pg_tables`처럼 카탈로그 컬럼을 그대로 노출하는 단순한 경우도 있고, `pg_publication_tables`처럼 와일드카드 게시 정의를 실제 테이블 목록으로 확장하는 계산적인 경우도 있다. 시스템 내부를 진단하거나 모니터링할 때는 Table 53.1에서 목적에 맞는 뷰를 찾은 뒤, 개별 문서에서 컬럼의 의미와 참조 대상을 확인하는 흐름이 유용하다.

---
> 🤖 작성 모델: `deepseek/deepseek-v4-flash-0731` (OpenRouter)
> 
> 참고한 공식문서:
> - [https://www.postgresql.org/docs/current/views-overview.html](https://www.postgresql.org/docs/current/views-overview.html)
> - [https://www.postgresql.org/docs/current/view-pg-publication-tables.html](https://www.postgresql.org/docs/current/view-pg-publication-tables.html)
> - [https://www.postgresql.org/docs/current/view-pg-tables.html](https://www.postgresql.org/docs/current/view-pg-tables.html)
