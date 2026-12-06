# Query(Text-to-SQL) 파이프라인

> **한 줄 요약**: 사용자의 조회성 질문을 LLM이 PostgreSQL `SELECT` 문으로 바꾸고, 검증 → 실행 → (실패 시 최대 3회 자가 교정) → 자연어 응답 순으로 처리합니다.

- 아키텍처: [`architecture.md`](../architecture.md)
- DB 스키마: [`schema.md`](../schema.md)
- Action(기존 API 활용) 파이프라인: [`action-pipeline.md`](action-pipeline.md)
- 코드 위치: [`app/ai/api_use/query/`](../../app/ai/api_use/query/)

## 전체 흐름

```
POST /chats
  │
  ├─ 0. 시맨틱 캐시 조회 (HIT면 바로 응답)                      routers/chat.py
  │
  ├─ 1. 질의 분류
  │     1차: get_api / get_my_profile / get_policy / ...    llm_use/llm_calling_langchain.py
  │     2차: QUERY / ACTION / GENERAL                        api_use/chat_classify.py
  │
  └─ QUERY ─▶ call_sql_pipeline()                             api_use/query/sql_pipeline.py
               │
               │  for attempt in range(3):
               │  ┌──────────────────────────────────────────────────────┐
               │  │ 2. SQL 생성 (1회차) / SQL 수정 (2~3회차)              │ generator.py
               │  │      ├ 관련 테이블 선택 (LLM)                         │
               │  │      ├ FK로 연결된 테이블까지 스키마 확장             │ schema_context.py
               │  │      └ 스키마 + Rule + Few-shot 프롬프트로 SQL 생성   │
               │  │ 3. Validation ──실패──▶ last_error 저장 후 continue  │ validator.py
               │  │ 4. 실행       ──실패──▶ last_error 저장 후 continue  │ executor.py
               │  │      └ 성공 ──▶ 5. 결과를 LLM으로 자연어 응답 생성    │ response.py
               │  └──────────────────────────────────────────────────────┘
               │
               └─ 3회 모두 실패 ──▶ 고정 오류 메시지 반환               response.py
```

| 단계 | 강의자료 항목 | 함수 | 파일 |
|---|---|---|---|
| 0 | (캐싱 전략) | `semantic_cache.search` | [`routers/chat.py#L37`](../../app/routers/chat.py#L37) |
| 1 | 질의 분류 | `classify_message_langchain` → `process_api_request` → `classify_intent` | [`chat.py#L45-L48`](../../app/routers/chat.py#L45-L48), [`chat_classify.py#L14-L54`](../../app/ai/api_use/chat_classify.py#L14-L54) |
| 2 | SQL 생성 요청 | `generate_sql` | [`generator.py#L45-L67`](../../app/ai/api_use/query/generator.py#L45-L67) |
| 3 | Validation | `validate_and_correct` | [`validator.py#L33-L123`](../../app/ai/api_use/query/validator.py#L33-L123) |
| 4 | 실행 / self-healing | `execute_sql`, `fix_sql` | [`executor.py#L8-L51`](../../app/ai/api_use/query/executor.py#L8-L51), [`generator.py#L93-L117`](../../app/ai/api_use/query/generator.py#L93-L117) |
| 5 | 최종 응답 | `format_sql_result` / `format_error_response` | [`response.py`](../../app/ai/api_use/query/response.py) |
| 전체 | 루프 오케스트레이션 | `call_sql_pipeline` | [`sql_pipeline.py#L9-L57`](../../app/ai/api_use/query/sql_pipeline.py#L9-L57) |

---

## 1. 질의 분류 (두 단계)

질문은 두 번 분류된 뒤에 Query 파이프라인으로 들어옵니다.

1. **1차 분류**: [`classify_message_langchain`](../../app/ai/llm_use/llm_calling_langchain.py#L39-L45)
   - `bind_tools(TOOLS)`로 Tool Calling을 해서 `get_api` / `get_my_profile` / `get_policy` 등 중 하나를 고릅니다.
   - 도구 정의: [`classification_list.py`](../../app/ai/llm_use/classification_list.py)
   - `get_api`일 때만 [`process_api_request`](../../app/ai/api_use/chat_classify.py#L14-L27)로 넘깁니다. ([`chat.py#L47-L48`](../../app/routers/chat.py#L47-L48))
2. **2차 분류**: [`classify_intent`](../../app/ai/api_use/chat_classify.py#L38-L54)
   - [`INTENT_LIST`](../../app/ai/api_use/intent_list.py)(QUERY / ACTION / GENERAL)를 도구로 묶고 `tool_choice="required"`로 셋 중 하나를 반드시 고르게 합니다. ([`chat_classify.py#L31-L35`](../../app/ai/api_use/chat_classify.py#L31-L35))
   - 예상하지 못한 응답이 오면 `QUERY`로 처리합니다. ([`chat_classify.py#L52-L54`](../../app/ai/api_use/chat_classify.py#L52-L54))
   - `QUERY`이면 [`call_sql_pipeline`](../../app/ai/api_use/query/sql_pipeline.py#L9)을 호출합니다. ([`chat_classify.py#L20-L21`](../../app/ai/api_use/chat_classify.py#L20-L21))

## 2. SQL 생성 요청 — [`generator.py`](../../app/ai/api_use/query/generator.py)

SQL 생성용 LLM은 `gpt-4.1-mini`, `temperature=0`, `max_tokens=1000`입니다. ([`generator.py#L20-L25`](../../app/ai/api_use/query/generator.py#L20-L25))

### 2-1. 관련 테이블 선택 (LLM)
[`_select_relevant_tables`](../../app/ai/api_use/query/generator.py#L70-L89)

- [`TABLE_DESCRIPTIONS`](../../app/ai/api_use/query/schema_context.py#L16-L21)(테이블명과 자연어 설명)를 프롬프트에 넣고, 관련 테이블을 콤마로 구분해 답하게 합니다.
- 응답 중 [`ALLOWED_TABLES`](../../app/ai/api_use/query/schema_context.py#L10)에 있는 이름만 남깁니다.

### 2-2. FK 관계로 스키마 확장
[`get_schema_context_by_tables`](../../app/ai/api_use/query/schema_context.py#L88-L104)

- [`_RELATIONSHIPS`](../../app/ai/api_use/query/schema_context.py#L67-L72)를 보고, 선택된 **자식** 테이블의 **부모** 테이블을 자동으로 추가합니다. ([`schema_context.py#L95-L97`](../../app/ai/api_use/query/schema_context.py#L95-L97))
  - 예) `chats` 선택 → `members` 추가, `orders` 선택 → `members`, `products` 추가
- 부모와 자식이 모두 포함된 관계만 `[테이블 관계]` 설명으로 붙입니다.
- 선택된 테이블이 없으면 전체 스키마([`get_schema_context`](../../app/ai/api_use/query/schema_context.py#L81-L84))를 씁니다.
- 스키마는 **DDL + 자연어 설명을 섞은 방식**입니다([`_build_ddl_block`](../../app/ai/api_use/query/schema_context.py#L76-L78)). `password` 같은 민감 컬럼은 DDL에서 뺐습니다. ([`_TABLE_DDL`](../../app/ai/api_use/query/schema_context.py#L25-L64))

### 2-3. Rule + Few-shot 프롬프트로 SQL 생성
[`generate_sql`](../../app/ai/api_use/query/generator.py#L45-L67)

- 시스템 프롬프트 = 스키마 + [`_SQL_RULES`](../../app/ai/api_use/query/generator.py#L28-L35) + [`FEW_SHOT_EXAMPLES`](../../app/ai/api_use/query/generator.py#L132-L156)
- `_SQL_RULES` 5가지
  1. SELECT 문만 생성
  2. 개인 데이터 테이블(`PERSONAL_TABLES`)은 `WHERE member_id = :current_member_id` 포함
  3. 집계가 아니면 `LIMIT 100`
  4. 설명이나 마크다운 없이 SQL만 출력
  5. 모든 테이블에 `del_yn = 'N'` 조건
- Few-shot 2개
  - 예시 1: 개인 주문 목록 (JOIN, `del_yn`, `ORDER BY`, `LIMIT`)
  - 예시 2: 최근 1달 주문 총액 (`SUM` 집계, 날짜 필터)

## 3. SQL Validation — [`validator.py`](../../app/ai/api_use/query/validator.py)

[`validate_and_correct`](../../app/ai/api_use/query/validator.py#L33-L123)는 [`ValidationResult`](../../app/ai/api_use/query/validator.py#L27-L31)(`is_valid`, `corrected_sql`, `error_message`)를 돌려줍니다. 검사 순서는 아래와 같습니다.

| 순서 | 강의자료 항목 | 내용 | 위치 |
|---|---|---|---|
| 1 | - | 빈 SQL 거부 | [`#L37-L42`](../../app/ai/api_use/query/validator.py#L37-L42) |
| 2 | ① 주석 제거 | `/* */`, `--` 주석 제거 ([`_remove_sql_comments`](../../app/ai/api_use/query/validator.py#L128-L135)) | [`#L47`](../../app/ai/api_use/query/validator.py#L47) |
| 3-1 | ② SELECT only | 첫 토큰이 `SELECT`인지 확인 | [`#L51-L57`](../../app/ai/api_use/query/validator.py#L51-L57) |
| 3-2 | ② SELECT only | 끝이 아닌 위치에 `;`가 있으면 다중 SQL로 보고 거부 (SQL Stacking 방지) | [`#L61-L68`](../../app/ai/api_use/query/validator.py#L61-L68) |
| 3-3 | ② 블랙리스트 | [`DANGEROUS_KEYWORDS`](../../app/ai/api_use/query/validator.py#L10-L21)(DML/DDL/DCL/트랜잭션/`pg_sleep` 등)를 단어 경계(`\b`) 기준으로 검사 | [`#L71-L81`](../../app/ai/api_use/query/validator.py#L71-L81) |
| 4 | ③ 테이블 화이트리스트 | `FROM`/`JOIN` 뒤 테이블명을 추출([`_extract_table_names`](../../app/ai/api_use/query/validator.py#L138-L147))해 `ALLOWED_TABLES`에 없는 것이 있으면 거부 | [`#L84-L92`](../../app/ai/api_use/query/validator.py#L84-L92) |
| 5 | ④ Row-Level Security | 개인 데이터 테이블([`PERSONAL_TABLES`](../../app/ai/api_use/query/schema_context.py#L13))을 쓰는데 `:current_member_id`가 없으면 거부 | [`#L96-L106`](../../app/ai/api_use/query/validator.py#L96-L106) |
| 6 | ⑤ LIMIT | `LIMIT`이 없으면 `LIMIT 100`([`MAX_ROWS`](../../app/ai/api_use/query/validator.py#L24))을 붙여 `corrected_sql`로 반환 | [`#L109-L116`](../../app/ai/api_use/query/validator.py#L109-L116) |

> 집계 쿼리처럼 LLM이 `LIMIT`을 생략한 경우에도 검증 단계에서 `LIMIT 100`이 붙습니다. 결과가 1행인 집계에는 영향이 없습니다.

## 4. 실행과 self-healing

### 4-1. 실행 — [`executor.py`](../../app/ai/api_use/query/executor.py)
- [`execute_sql`](../../app/ai/api_use/query/executor.py#L8-L51)은 `text(sql)`에 `{"current_member_id": <JWT 회원 ID>}`를 **바인딩 파라미터**로 넘겨 실행합니다. ([`sql_pipeline.py#L40-L42`](../../app/ai/api_use/query/sql_pipeline.py#L40-L42))
  - LLM은 회원 ID 값을 직접 쓰지 않고 `:current_member_id` 자리표시자만 씁니다. 실제 값은 서버가 넣습니다.
- 결과는 `[{컬럼: 값}, ...]`으로 바꾸고, `Decimal`과 `datetime`은 JSON으로 직렬화할 수 있게 변환합니다. ([`_serialize_value`](../../app/ai/api_use/query/executor.py#L54-L65))
- `ProgrammingError`, `DataError` 같은 SQLAlchemy 예외는 사람이 읽을 수 있는 오류 메시지로 바꿔 다시 던집니다. 이 메시지는 다음 회차 `fix_sql`의 입력이 됩니다.

### 4-2. 재시도 루프 — [`sql_pipeline.py`](../../app/ai/api_use/query/sql_pipeline.py)
- `for attempt in range(3)`: 총 3회까지 시도합니다. ([`#L18`](../../app/ai/api_use/query/sql_pipeline.py#L18))
  - 1회차: `generate_sql(user_message)` ([`#L20-L22`](../../app/ai/api_use/query/sql_pipeline.py#L20-L22))
  - 2~3회차: `fix_sql(current_sql, last_error)` ([`#L23-L30`](../../app/ai/api_use/query/sql_pipeline.py#L23-L30))
- 검증에 실패하거나([`#L33-L36`](../../app/ai/api_use/query/sql_pipeline.py#L33-L36)) 실행에 실패하면([`#L50-L56`](../../app/ai/api_use/query/sql_pipeline.py#L50-L56)) `last_error`를 저장하고 다음 회차로 넘어갑니다.

### 4-3. SQL 자가 교정 — [`fix_sql`](../../app/ai/api_use/query/generator.py#L93-L117)
- 실패한 SQL에서 테이블명을 다시 뽑고([`_tables_from_sql`](../../app/ai/api_use/query/generator.py#L121-L124)), 그 테이블 기준으로 스키마를 다시 만듭니다.
- 프롬프트 = 스키마 + `_SQL_RULES` + 원본 SQL + 오류 메시지. LLM에게 고친 SQL을 요청합니다.

## 5. 최종 응답 — [`response.py`](../../app/ai/api_use/query/response.py)

- **성공**: [`format_sql_result`](../../app/ai/api_use/query/response.py#L19-L59)
  - 결과가 0건이면 LLM을 호출하지 않고 고정 문구로 답합니다.
  - 결과가 많으면 **앞 50행만** JSON으로 프롬프트에 넣고, 전체 건수도 함께 알려줍니다.
  - 응답용 LLM은 `gpt-4.1-mini`, `temperature=0.3`입니다. ([`#L11-L16`](../../app/ai/api_use/query/response.py#L11-L16))
- **3회 모두 실패**: [`format_error_response`](../../app/ai/api_use/query/response.py#L63-L68)
  - 내부 오류는 로그에만 남기고, 사용자에게는 "질문을 더 구체적으로 다시 입력해 주세요"라는 고정 메시지를 보냅니다.

이 응답은 [`chat.py#L67`](../../app/routers/chat.py#L67)에서 시맨틱 캐시에 저장되고, [`chat.py#L75-L83`](../../app/routers/chat.py#L75-L83)에서 `chats` 테이블에 기록됩니다.

---

## 참고: LangGraph 버전 — [`sql_graph.py`](../../app/ai/langgraph/sql_graph.py)

같은 함수들(`generate_sql`, `validate_and_correct`, `execute_sql`, `fix_sql`)을 노드로 감싸 `for` 루프 대신 **그래프 사이클**로 표현한 버전입니다. 지금은 [`chat.py#L69-L72`](../../app/routers/chat.py#L69-L72)에서 주석 처리되어 있습니다.

```
generate_sql ─▶ validate_sql ─▶ execute_sql ─▶ format_success ─▶ END
                    │  ▲            │
                (invalid)      (실행 실패)
                    ▼  └────────────┘
                 fix_sql ──▶ (재시도 한도 초과) format_failure ─▶ END
```

- 분기 함수: [`route_after_validate`](../../app/ai/langgraph/sql_graph.py#L53-L59), [`route_after_execute`](../../app/ai/langgraph/sql_graph.py#L77-L83)
- 재시도 한도: `MAX_ATTEMPTS = 3` ([`#L20`](../../app/ai/langgraph/sql_graph.py#L20))
- 차이점: 끝까지 실패하면 `escalate: True`를 돌려주고, 메인 그래프가 1차 분류부터 다시 시도할 수 있습니다. ([`format_failure_node`](../../app/ai/langgraph/sql_graph.py#L93-L99))
