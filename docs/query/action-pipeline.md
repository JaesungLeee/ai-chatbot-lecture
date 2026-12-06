# Action(기존 API 활용) 파이프라인

> **한 줄 요약**: INSERT/UPDATE/DELETE 요청은 SQL을 만들지 않고, LLM이 **이미 있는 서비스 함수(API) 중 하나와 그 파라미터**를 Tool Calling으로 고르게 한 뒤 서버가 그 함수를 실행합니다.

- 아키텍처: [`architecture.md`](../architecture.md)
- LLM 호출 · Tool Calling 기본: [`llm-calling.md`](../llm/llm-calling.md)
- Query(Text-to-SQL) 파이프라인: [`query-pipeline.md`](query-pipeline.md)
- 코드 위치: [`app/ai/api_use/action/`](../../app/ai/api_use/action/)

## 강의자료 요약 (Action-기존API활용)

1. **왜 SQL을 만들지 않나**: 조회 이외의 Insert, Update, Delete는 LLM이 SQL을 만들면 위험합니다. 그래서 이미 만들어 둔 함수(API)로 처리합니다.
2. **작업 절차**
   1. 사용자 질의를 조회(Query)가 아닌 **Action**으로 분류
   2. "사용자 질의 + API 목록"을 프롬프트로 요청
   3. LLM이 실행할 함수를 선택
      - 맞는 함수가 있으면 정상 실행
      - 맞는 함수가 없거나 **파라미터가 부족하면 실행하지 않음**
3. **Tool Calling으로 함수와 파라미터 선택**
   - 요청: `ACTION_LIST`(tools)의 `name`, `description`을 보고 LLM이 함수를 고르고, `properties`, `required`로 꼭 필요한 파라미터를 판단합니다.
   - 응답: `tool_calls[0]["name"]`이 실행할 함수, `tool_calls[0]["args"]`가 함수의 매개변수입니다.
   - 예) "1번 상품 5개 주문해줘" → 함수 `place_order`, 파라미터 `{product_id: 1, quantity: 5}`
   - 필수 파라미터가 없으면 LLM은 tool을 고르지 않습니다.

이 프로젝트는 위 절차에 **"카테고리 분류" 단계를 하나 더** 넣었습니다. 카테고리(order/product)를 먼저 고른 뒤, 그 카테고리의 API 목록만 LLM에 넘깁니다.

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
  └─ ACTION ─▶ call_action_pipeline()                         api_use/action/action_pipeline.py
               │
               ├─ 2. 카테고리 분류 (order / product)            action_pipeline._classify_category
               │      └ 목록에 없는 값 ──▶ "처리할 수 없는 요청입니다."
               │
               ├─ 3. 카테고리의 ACTION_LIST만 bind_tools        registry.get_action_name
               │      LLM이 함수 이름 + args 선택
               │      └ tool 미선택(파라미터 부족 등) ──▶ LLM 안내 문구 반환
               │
               └─ 4. 이름으로 핸들러를 찾아 실행                registry.execute_action
                      handler ─▶ 기존 서비스 함수             services/order_service.py
                      │                                     services/product_service.py
                      ├ 성공 ──▶ 고정 포맷 응답 문자열
                      └ 예외 ──▶ "요청 처리 중 오류가 발생했습니다: ..."
```

| 단계 | 강의자료 항목 | 함수 | 파일 |
|---|---|---|---|
| 1 | Action으로 분류 | `classify_intent` → `process_api_request` | [`chat_classify.py#L14-L54`](../../app/ai/api_use/chat_classify.py#L14-L54), [`intent_list.py#L11-L17`](../../app/ai/api_use/intent_list.py#L11-L17) |
| 2 | (프로젝트 추가) 카테고리 분류 | `_classify_category` | [`action_pipeline.py#L44-L64`](../../app/ai/api_use/action/action_pipeline.py#L44-L64) |
| 3 | 질의 + API 목록으로 함수 선택 | `get_action_name` | [`registry.py#L63-L80`](../../app/ai/api_use/action/registry.py#L63-L80) |
| 3 | API 목록(tools) | `ACTION_LIST` | [`order_actions.py#L8-L47`](../../app/ai/api_use/action/order_actions.py#L8-L47), [`product_actions.py#L7-L70`](../../app/ai/api_use/action/product_actions.py#L7-L70) |
| 4 | 기존 API로 실행 | `execute_action` → 핸들러 | [`registry.py#L47-L52`](../../app/ai/api_use/action/registry.py#L47-L52) |
| 전체 | 오케스트레이션 | `call_action_pipeline` | [`action_pipeline.py#L13-L31`](../../app/ai/api_use/action/action_pipeline.py#L13-L31) |

---

## 1. Action으로 분류

Query 파이프라인과 같은 두 단계 분류를 거칩니다. (자세한 내용은 [`query-pipeline.md` 1장](query-pipeline.md#1-질의-분류-두-단계))

- 1차 분류에서 `get_api`가 나오면 [`process_api_request`](../../app/ai/api_use/chat_classify.py#L14-L27)를 호출합니다. ([`chat.py#L47-L48`](../../app/routers/chat.py#L47-L48))
- 2차 분류 [`classify_intent`](../../app/ai/api_use/chat_classify.py#L38-L54)가 [`INTENT_LIST`](../../app/ai/api_use/intent_list.py)의 `ACTION`을 고르면 [`call_action_pipeline`](../../app/ai/api_use/action/action_pipeline.py#L13)으로 갑니다. ([`chat_classify.py#L23-L24`](../../app/ai/api_use/chat_classify.py#L23-L24))
- `ACTION` 도구의 description에 "상품 주문해줘, 새 상품 등록해줘, 주문 취소해줘, 재고 수정해줘" 같은 예시를 적어 분류 기준을 줍니다. ([`intent_list.py#L14`](../../app/ai/api_use/intent_list.py#L14))

## 2. 카테고리 분류 — [`_classify_category`](../../app/ai/api_use/action/action_pipeline.py#L44-L64)

강의자료의 절차에는 없는, 이 프로젝트가 추가한 단계입니다. API가 많아지면 전체 목록을 매번 프롬프트에 넣기 부담스러우므로 범위를 먼저 좁힙니다.

- [`CATEGORY_DESCRIPTIONS`](../../app/ai/api_use/action/registry.py#L11-L14)를 `"order: 주문 생성, 주문 취소 등 주문관련"` 같은 줄로 바꿔([`get_category_descriptions`](../../app/ai/api_use/action/registry.py#L17-L22)) 시스템 프롬프트에 넣습니다.
- Tool Calling 대신 `StrOutputParser()`로 카테고리 이름만 텍스트로 받습니다. 그래서 LLM 설정은 `temperature=0`, `max_tokens=20`입니다. ([`action_pipeline.py#L36-L41`](../../app/ai/api_use/action/action_pipeline.py#L36-L41))
- 자유 텍스트라 결과가 [`ACTION_CATEGORIES`](../../app/ai/api_use/action/registry.py#L26-L29)에 없으면 `None`을 돌려주고([`#L59-L62`](../../app/ai/api_use/action/action_pipeline.py#L59-L62)), 파이프라인은 "처리할 수 없는 요청입니다."로 끝납니다. ([`#L15-L17`](../../app/ai/api_use/action/action_pipeline.py#L15-L17))
- 고른 카테고리의 `ACTION_LIST`만 꺼냅니다. ([`get_action_list_by_category`](../../app/ai/api_use/action/registry.py#L31-L32))

## 3. 함수와 파라미터 선택 (Tool Calling)

### 3-1. API 목록 = `ACTION_LIST`

강의자료의 "tools를 활용한 실제 요청 예시"가 [`order_actions.py`의 `ACTION_LIST`](../../app/ai/api_use/action/order_actions.py#L8-L47)와 같습니다. 각 카테고리 모듈은 OpenAI function calling 형식으로 API를 정의합니다.

| 카테고리 | action | required | 정의 위치 |
|---|---|---|---|
| order | `place_order` | `product_id`, `quantity` | [`order_actions.py#L9-L29`](../../app/ai/api_use/action/order_actions.py#L9-L29) |
| order | `cancel_order` | `order_id` | [`order_actions.py#L30-L46`](../../app/ai/api_use/action/order_actions.py#L30-L46) |
| product | `register_product` | `name`, `category`, `price`, `stock` | [`product_actions.py#L8-L36`](../../app/ai/api_use/action/product_actions.py#L8-L36) |
| product | `update_product` | `product_id` (나머지는 선택) | [`product_actions.py#L37-L69`](../../app/ai/api_use/action/product_actions.py#L37-L69) |

- `name`, `description` → LLM이 어떤 함수를 쓸지 고르는 근거
- `properties`, `required` → LLM이 사용자 문장에서 뽑아야 할 파라미터와 필수 여부를 판단하는 근거
- `member_id`(현재 로그인 회원)는 파라미터에 **없습니다**. LLM이 정하지 않고 서버가 JWT에서 꺼낸 값을 넣습니다. (4장 참고)

### 3-2. 선택 — [`get_action_name`](../../app/ai/api_use/action/registry.py#L63-L80)

```py
llm_with_actions = _llm.bind_tools(action_list)           # 카테고리의 ACTION_LIST만 전달
chain = prompt | llm_with_actions
response = chain.invoke({"user_message": user_message})

if not response.tool_calls:                               # 필수 파라미터 부족 등
    return None, response.content or "요청을 처리하려면 더 구체적인 정보가 필요합니다."

action_call = response.tool_calls[0]
return action_call["name"], action_call["args"]           # "place_order", {"product_id": 1, "quantity": 5}
```

- LLM은 `gpt-4.1-mini`, `temperature=0`입니다. ([`registry.py#L55-L59`](../../app/ai/api_use/action/registry.py#L55-L59))
- `tool_choice`를 지정하지 않으므로(기본 `auto`) LLM이 **도구를 고르지 않을 수 있습니다**. 2차 분류(`tool_choice="required"`)와 다른 점입니다.
- 시스템 프롬프트에서 "파라미터가 불명확하면 함수를 호출하지 말고 어떤 정보가 필요한지 안내하라"고 지시합니다. ([`#L66-L68`](../../app/ai/api_use/action/registry.py#L66-L68))
  - 강의자료의 "필수 파라미터가 없다면 LLM은 tool 선택 X"를 구현한 부분입니다.
  - 이때 `response.content`에 LLM이 쓴 안내 문구가 들어 있고, 파이프라인은 이 문구를 그대로 사용자에게 돌려줍니다. ([`action_pipeline.py#L22-L25`](../../app/ai/api_use/action/action_pipeline.py#L22-L25))

**예시**

| 사용자 메시지 | 결과 |
|---|---|
| "1번 상품 5개 주문해줘" | `place_order`, `{"product_id": 1, "quantity": 5}` → 실행 |
| "3번 주문 취소해줘" | `cancel_order`, `{"order_id": 3}` → 실행 |
| "2번 상품 가격 15000원으로 바꿔줘" | `update_product`, `{"product_id": 2, "price": 15000}` → 실행 |
| "상품 하나 주문해줘" | tool 미선택 → "어떤 상품을 몇 개 주문할지 알려주세요" 같은 안내 |

## 4. 기존 API 실행 — [`execute_action`](../../app/ai/api_use/action/registry.py#L47-L52)

### 4-1. 레지스트리 구조 — [`registry.py`](../../app/ai/api_use/action/registry.py)

```
ACTION_CATEGORIES = {"order": order_actions, "product": product_actions}   # 카테고리 → 모듈
                              │                     │
                        ACTION_LIST          ACTION_LIST                    # LLM에 줄 tools
                        HANDLERS             HANDLERS                       # 이름 → 핸들러 함수
                              └──────────┬──────────┘
                                 _ACTION_HANDLERS                           # 모든 HANDLERS를 합친 dict
```

- 각 모듈은 `ACTION_LIST`와 `HANDLERS` 두 가지만 내보냅니다. ([`order_actions.py#L80-L83`](../../app/ai/api_use/action/order_actions.py#L80-L83), [`product_actions.py#L108-L111`](../../app/ai/api_use/action/product_actions.py#L108-L111))
- 서버 시작 시 모든 `HANDLERS`를 [`_ACTION_HANDLERS`](../../app/ai/api_use/action/registry.py#L41-L44)로 합칩니다.
- `execute_action`은 LLM이 고른 이름으로 핸들러를 찾아 `handler(args, db, member_id)`로 호출합니다. 등록되지 않은 이름이면 `ValueError`를 냅니다.
- **새 API 추가 방법**: 모듈에 `ACTION_LIST` 항목과 핸들러를 추가하고 `HANDLERS`에 등록합니다. 새 카테고리라면 `CATEGORY_DESCRIPTIONS`와 `ACTION_CATEGORIES`에도 한 줄씩 추가합니다.

### 4-2. 핸들러 → 기존 서비스 함수

핸들러는 REST 라우터가 쓰는 **같은 서비스 함수**를 호출하고, 결과를 사람이 읽을 문장으로 만듭니다. 강의자료의 "이미 기존에 만들어져 있는 함수(API)를 통해 작업 처리"가 이 부분입니다.

| action | 핸들러 | 호출하는 서비스 함수 | 같은 함수를 쓰는 REST API |
|---|---|---|---|
| `place_order` | [`_place_order`](../../app/ai/api_use/action/order_actions.py#L64-L76) | [`order_service.place_order`](../../app/services/order_service.py#L11-L29) | [`POST /orders`](../../app/routers/order.py#L13-L24) |
| `cancel_order` | [`_cancel_order`](../../app/ai/api_use/action/order_actions.py#L50-L61) | [`order_service.cancel_order`](../../app/services/order_service.py#L32-L52) | [`DELETE /orders/{order_id}`](../../app/routers/order.py#L35-L44) |
| `register_product` | [`_register_product`](../../app/ai/api_use/action/product_actions.py#L93-L104) | [`product_service.register_product`](../../app/services/product_service.py#L17-L24) | [`POST /products`](../../app/routers/product.py#L12-L21) |
| `update_product` | [`_update_product`](../../app/ai/api_use/action/product_actions.py#L74-L90) | [`product_service.update_product`](../../app/services/product_service.py#L27-L41) | [`PUT /products/{product_id}`](../../app/routers/product.py#L31-L44) |

- `member_id`는 LLM이 아니라 [`chat.py#L48`](../../app/routers/chat.py#L48)의 `current_member.id`(JWT)에서 옵니다. 그래서 LLM이 다른 회원 ID를 넣을 수 없습니다.
- 권한·재고 검사는 서비스 계층이 합니다. 예) 재고 부족([`order_service.py#L15-L20`](../../app/services/order_service.py#L15-L20)), 본인 주문만 취소([`#L39-L40`](../../app/services/order_service.py#L39-L40)), 본인 상품만 수정([`product_service.py#L31-L32`](../../app/services/product_service.py#L31-L32))
- `update_product`는 `product_id`를 뺀 나머지 `args`를 변경할 필드로 넘깁니다. 바꿀 필드가 없으면 서비스 함수를 호출하지 않습니다. ([`product_actions.py#L76-L79`](../../app/ai/api_use/action/product_actions.py#L76-L79))

### 4-3. 응답

- **성공**: 핸들러가 만든 고정 포맷 문자열을 그대로 돌려줍니다. Query 파이프라인과 달리 응답 생성용 LLM을 한 번 더 호출하지 않습니다.
- **실패**: 서비스 함수가 던진 `ValueError` 등을 잡아 "요청 처리 중 오류가 발생했습니다: ..."로 돌려줍니다. ([`action_pipeline.py#L27-L31`](../../app/ai/api_use/action/action_pipeline.py#L27-L31)) Query 파이프라인처럼 재시도하지 않습니다.

이 응답은 [`chat.py#L67`](../../app/routers/chat.py#L67)에서 시맨틱 캐시에 저장되고, [`chat.py#L75-L83`](../../app/routers/chat.py#L75-L83)에서 `chats` 테이블에 기록됩니다.

> **주의 (캐시)**: Action 응답도 시맨틱 캐시에 저장되므로, 같은 회원이 거의 같은 문장("1번 상품 5개 주문해줘")을 다시 보내면 캐시 HIT로 **실행 없이 이전 응답만** 돌아올 수 있습니다. 또 `POST /orders`는 주문 후 `semantic_cache.flush_by_member`를 호출하지만([`order.py#L21-L22`](../../app/routers/order.py#L21-L22)), 챗봇 경로의 `place_order`/`cancel_order`는 캐시를 지우지 않습니다.

---

## Query 파이프라인과 비교

| 구분 | Query (Text-to-SQL) | Action (기존 API 활용) |
|---|---|---|
| 대상 작업 | SELECT (조회/통계) | INSERT / UPDATE / DELETE |
| LLM이 만드는 것 | SQL 문 | 함수 이름 + 파라미터(`args`) |
| LLM 출력 형식 | 텍스트(SQL) | Tool Calling 구조화 응답 |
| 안전장치 | Validator(블랙리스트, 화이트리스트, RLS, LIMIT) | 미리 정의한 함수만 실행 가능, 서비스 계층의 권한 검사 |
| 회원 ID | `:current_member_id` 바인딩 | 핸들러 인자로 서버가 주입 |
| 실패 시 | 최대 3회 self-healing | 오류 메시지 반환 (LangGraph 버전은 재시도) |
| 최종 응답 | 결과를 LLM으로 자연어 변환 | 핸들러의 고정 포맷 문자열 |

## 참고: LangGraph 버전 — [`action_graph.py`](../../app/ai/langgraph/action_graph.py)

같은 함수(`_classify_category`, `get_action_list_by_category`, `get_action_name`, `execute_action`)를 노드로 감싼 버전입니다. ([`#L17-L18`](../../app/ai/langgraph/action_graph.py#L17-L18)) [`get_api_graph.py#L45`](../../app/ai/langgraph/get_api_graph.py#L45)에서 서브그래프로 붙고, 지금은 [`chat.py#L69-L72`](../../app/routers/chat.py#L69-L72)에서 주석 처리되어 있습니다.

```
classify_category ─(카테고리 없음)─▶ cannot_process ─▶ END
      │
      ▼
select_action ─(tool 미선택)─▶ END (안내 메시지)
      │
      ▼
execute_action ─(성공)──────────────────────▶ END
      │(실패, 재시도 가능) ──▶ select_action
      └(재시도 소진) ──▶ action_failed ─▶ END (escalate)
```

- 함수 버전과 달리 실행에 실패하면 `select_action`으로 돌아가 **최대 2회**(`MAX_ATTEMPTS`) 다시 시도합니다. ([`#L41`](../../app/ai/langgraph/action_graph.py#L41), [`route_after_execute`](../../app/ai/langgraph/action_graph.py#L105-L111))
- 끝까지 실패하면 `escalate: True`를 돌려주고, 메인 그래프가 1차 분류부터 다시 시도할 수 있습니다. ([`action_failed_node`](../../app/ai/langgraph/action_graph.py#L84-L89))

### HITL (실행 전 사용자 확인)

DB를 바꾸는 작업이라 실행 전에 사용자에게 확인을 받는 버전도 있습니다. [`build_action_graph`](../../app/ai/langgraph/action_graph.py#L119-L121)에서 `execute_action_node` 대신 [`execute_action_node_hitl`](../../app/ai/langgraph/action_graph.py#L57-L82)을 쓰고, 멈춘 상태를 저장하도록 [`main_graph.py#L168-L170`](../../app/ai/langgraph/main_graph.py#L168-L170)의 `checkpointer` 컴파일을 켠 뒤, [`chat.py#L72`](../../app/routers/chat.py#L72)의 `run_chat_graph_hitl`을 쓰면 됩니다.

1. `interrupt({"action_name", "args"})`로 실행 직전에 멈추고 상태를 checkpoint에 저장 ([`action_graph.py#L62-L66`](../../app/ai/langgraph/action_graph.py#L62-L66))
2. [`run_chat_graph_hitl`](../../app/ai/langgraph/main_graph.py#L202-L241)이 "다음 작업을 진행할까요?" 확인 문구를 응답 ([`main_graph.py#L233-L240`](../../app/ai/langgraph/main_graph.py#L233-L240))
3. 다음 메시지가 오면 멈춘 checkpoint가 있는지 보고, "예/네/yes/승인"이면 `approve`로 `Command(resume=decision)` ([`main_graph.py#L207-L218`](../../app/ai/langgraph/main_graph.py#L207-L218))
4. `approve`가 아니면 실행하지 않고 "요청하신 작업을 취소했습니다." ([`action_graph.py#L67-L69`](../../app/ai/langgraph/action_graph.py#L67-L69))
