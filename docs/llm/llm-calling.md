# LLM 호출: 질의 분류와 Tool Calling

> **한 줄 요약**: `/chats`로 들어온 질문을 Tool Calling으로 **두 번 분류**(1차: 업무 종류, 2차: QUERY/ACTION/GENERAL)하고, ACTION이면 Tool Calling으로 **실행할 API와 파라미터까지** 고릅니다. 같은 작업을 OpenAI SDK와 LangChain 두 방식으로 모두 구현해 두었습니다.

- 아키텍처: [`architecture.md`](../architecture.md)
- Query(Text-to-SQL) 파이프라인: [`query-pipeline.md`](../query/query-pipeline.md)
- Action(기존 API 활용) 파이프라인: [`action-pipeline.md`](../query/action-pipeline.md)
- 코드 위치: [`app/ai/llm_use/`](../../app/ai/llm_use/), [`app/ai/api_use/`](../../app/ai/api_use/)

## 전체 흐름

```
POST /chats                                                   routers/chat.py
  │
  ├─ 0. 시맨틱 캐시 조회 (HIT면 바로 응답)
  │
  ├─ 1. 1차 분류 (Tool Calling, tools = TOOLS)                 llm_use/llm_calling_langchain.py
  │     ├ get_api        ─▶ 2차 분류로
  │     ├ get_my_profile ─▶ 내 정보 조회 → sLLM(Ollama) 응답
  │     ├ get_policy     ─▶ 벡터DB 검색 → LLM 응답 (RAG)
  │     └ 툴 선택 X      ─▶ 일반 응답
  │
  └─ 2. 2차 분류 (Tool Calling, tools = INTENT_LIST, required)  api_use/chat_classify.py
        ├ QUERY   ─▶ Text-to-SQL 파이프라인                     api_use/query/
        ├ ACTION  ─▶ 3. Action 파이프라인                       api_use/action/
        │             ├ 카테고리 분류 (일반 텍스트 응답)
        │             └ API 선택 + 파라미터 추출 (Tool Calling, tools = ACTION_LIST)
        └ GENERAL ─▶ 일반 응답 (LCEL)
```

| 단계 | 강의자료 항목 | 함수 | 파일 |
|---|---|---|---|
| 1 | 도구 호출(Tool calling) | `classify_message_langchain` | [`llm_calling_langchain.py#L33-L45`](../../app/ai/llm_use/llm_calling_langchain.py#L33-L45) |
| 1 | (SDK 버전) | `classify_message` | [`llm_calling_simple.py#L25-L40`](../../app/ai/llm_use/llm_calling_simple.py#L25-L40) |
| 1 | 라우팅 | `create_chat` | [`chat.py#L45-L63`](../../app/routers/chat.py#L45-L63) |
| 2 | Query/Action/General 구분 | `process_api_request`, `classify_intent` | [`chat_classify.py#L14-L54`](../../app/ai/api_use/chat_classify.py#L14-L54) |
| 3 | Action-기존API활용 | `call_action_pipeline`, `get_action_name` | [`action_pipeline.py#L13-L31`](../../app/ai/api_use/action/action_pipeline.py#L13-L31), [`registry.py#L63-L80`](../../app/ai/api_use/action/registry.py#L63-L80) |
| - | LLM호출 기본 (일반 응답) | `generate_response` / `generate_general_response` | [`llm_calling_simple.py#L6-L22`](../../app/ai/llm_use/llm_calling_simple.py#L6-L22), [`llm_calling_langchain.py#L23-L30`](../../app/ai/llm_use/llm_calling_langchain.py#L23-L30) |

---

## 1. 도구(Tool) 정의

Tool Calling에서 LLM은 각 도구의 `name`과 `description`을 보고 하나를 고릅니다. 이 프로젝트에는 쓰임새가 다른 도구 목록이 세 개 있습니다.

| 목록 | 쓰는 곳 | 도구 | 파라미터 |
|---|---|---|---|
| [`TOOLS`](../../app/ai/llm_use/classification_list.py) | 1차 분류 | `get_api`, `get_my_profile`, `get_policy` | 없음 (분류만) |
| [`INTENT_LIST`](../../app/ai/api_use/intent_list.py) | 2차 분류 | `QUERY`, `ACTION`, `GENERAL` | 없음 (분류만) |
| [`order_actions.ACTION_LIST`](../../app/ai/api_use/action/order_actions.py#L8-L47), [`product_actions.ACTION_LIST`](../../app/ai/api_use/action/product_actions.py#L7) | Action 실행 | `place_order`, `cancel_order`, `register_product`, `update_product` | 있음 (`properties`, `required`) |

- 분류용 도구는 `"properties": {}`처럼 파라미터가 비어 있습니다. 실제로 함수를 실행하려는 게 아니라 **고른 도구의 이름을 분류 결과로 쓰기** 때문입니다. ([`classification_list.py#L1-L27`](../../app/ai/llm_use/classification_list.py#L1-L27))
- Action용 도구에는 `required`가 있어서, 필수 값이 질문에 없으면 LLM이 도구를 고르지 않습니다. ([`order_actions.py#L14-L26`](../../app/ai/api_use/action/order_actions.py#L14-L26))

> 왜 일반 텍스트 분류 대신 Tool Calling을 쓰나요? [`llm_calling_simple.py#L43-L75`](../../app/ai/llm_use/llm_calling_simple.py#L43-L75)에 주석으로 남겨 둔 "프롬프트로만 분류하는" 예전 방식은 "get_orders입니다."처럼 답의 형태가 매번 달라질 수 있습니다. Tool Calling은 `tool_calls[0].name`이라는 정해진 자리에 답이 들어오므로 코드에서 처리하기 쉽습니다.

---

## 2. OpenAI SDK로 호출하기

파일: [`app/ai/llm_use/llm_calling_simple.py`](../../app/ai/llm_use/llm_calling_simple.py)

### 일반 응답: [`generate_response`](../../app/ai/llm_use/llm_calling_simple.py#L6-L22)

```py
client.chat.completions.create(
    model="gpt-4.1-mini",
    messages=[{"role": "system", ...}, {"role": "user", "content": user_message}],
    temperature=0.5,
)
return response.choices[0].message.content.strip()
```

- `messages`에 `system`/`user` 역할을 나눠 직접 넣습니다.
- 응답 JSON에서 `choices[0].message.content`를 직접 꺼냅니다.

### Tool Calling 분류: [`classify_message`](../../app/ai/llm_use/llm_calling_simple.py#L25-L40)

```py
response = client.chat.completions.create(
    model="gpt-4.1-mini",
    messages=[{"role": "user", "content": message}],
    tools=TOOLS,           # 넘기면 툴 호출 모드
    tool_choice="auto",    # 맞는 툴이 없으면 선택 안 함
    temperature=0,         # 분류는 일관성이 중요
)
tool_calls = response.choices[0].message.tool_calls
return tool_calls[0].function.name    # 객체 속성으로 접근
```

- 도구 목록은 **요청할 때마다** `tools=` 파라미터로 넘깁니다.
- 결과는 `tool_calls[0].function.name`처럼 객체 속성으로 꺼냅니다.
- 지금 `/chats` 라우터는 이 함수를 import만 하고([`chat.py#L9`](../../app/routers/chat.py#L9)) 실제로는 LangChain 버전을 씁니다. 비교 학습용으로 남겨 둔 코드입니다.

---

## 3. LangChain으로 호출하기

파일: [`app/ai/llm_use/llm_calling_langchain.py`](../../app/ai/llm_use/llm_calling_langchain.py)

### 일반 응답 (LCEL): [`generate_general_response`](../../app/ai/llm_use/llm_calling_langchain.py#L23-L30)

```py
llm_chat = ChatOpenAI(model="gpt-4.1-mini", temperature=0.5, max_tokens=500)   # 1. LLM 객체

prompt = ChatPromptTemplate.from_messages([                                     # 2. 프롬프트
    ("system", "..."), ("user", "{user_message}"),
])
chain = prompt | llm_chat | StrOutputParser()                                   # 3. LCEL 파이프
return chain.invoke({"user_message": user_message})                             # 4. 실행 + 변수 주입
```

- LLM 객체 정의: [`llm_calling_langchain.py#L14-L20`](../../app/ai/llm_use/llm_calling_langchain.py#L14-L20)
- `StrOutputParser()`가 응답에서 문자열만 꺼내 주므로 `choices[0]...`를 직접 다룰 필요가 없습니다.
- 같은 패턴으로 참고 데이터(`{data}`)를 프롬프트에 넣는 RAG 응답 [`generate_response_langchain`](../../app/ai/llm_use/llm_calling_langchain.py#L54-L66), 대화 이력을 넣는 [`generate_response_langchain_memory`](../../app/ai/llm_use/llm_calling_langchain.py#L71-L93)도 구현되어 있습니다.

### 모델 교체: [`generate_response_langchain_sllm`](../../app/ai/llm_use/llm_calling_langchain.py#L97-L114)

```py
llm_response_llama = ChatOllama(model="llama3.2:3b", temperature=0.3)
chain = prompt | llm_response_llama | StrOutputParser()
```

`ChatOpenAI`를 `ChatOllama`로 바꾸기만 하고 프롬프트, 파이프, 파서는 그대로 씁니다. 강의자료의 "공통 인터페이스로 모델 교체가 쉽다"는 설명을 실제로 보여 주는 예시입니다. ([`llm_calling_langchain.py#L10-L13`](../../app/ai/llm_use/llm_calling_langchain.py#L10-L13) 주석 참고)

### Tool Calling 분류: [`classify_message_langchain`](../../app/ai/llm_use/llm_calling_langchain.py#L33-L45)

```py
llm_with_tools = llm_classify.bind_tools(TOOLS)   # 도구를 모델에 미리 묶어 둠

response = llm_with_tools.invoke(message)
tool_calls = response.tool_calls
return tool_calls[0]["name"]                      # dict로 접근
```

- 도구는 `bind_tools`로 **모델 객체를 만들 때 한 번만** 묶습니다. ([`#L38`](../../app/ai/llm_use/llm_calling_langchain.py#L38))
- 응답의 `tool_calls`가 `{"name", "args", "id"}` 형태의 dict 리스트로 정리되어 나옵니다.

---

## 4. 사용자 질의 분류 (2단계)

### 1차 분류: 업무 종류

[`create_chat`](../../app/routers/chat.py#L28-L84)에서 캐시가 MISS일 때 [`classify_message_langchain`](../../app/routers/chat.py#L45)을 호출하고, 결과에 따라 분기합니다. ([`chat.py#L47-L63`](../../app/routers/chat.py#L47-L63))

| 결과 | 처리 | 응답 생성 |
|---|---|---|
| `get_api` | [`process_api_request`](../../app/ai/api_use/chat_classify.py#L14-L27) (2차 분류) | 파이프라인별 |
| `get_my_profile` | `my_page()`로 회원정보 조회 | sLLM (`generate_response_langchain_sllm`) — 민감정보라 외부 LLM 대신 로컬 모델 사용 |
| `get_policy` | `search_policy()` 벡터 검색 | `generate_response_langchain` (RAG) |
| 그 외 (툴 선택 X) | - | `generate_general_response` |

### 2차 분류: QUERY / ACTION / GENERAL

[`classify_intent`](../../app/ai/api_use/chat_classify.py#L38-L54)

```py
_llm_classify = ChatOpenAI(model="gpt-4.1-mini", temperature=0) \
    .bind_tools(INTENT_LIST, tool_choice="required")     # 셋 중 하나를 반드시 고름

chain = classify_prompt | _llm_classify                   # 파서 없이 AIMessage를 그대로 받음
response = chain.invoke({"user_message": user_message})
intent = response.tool_calls[0]["name"].strip().upper()
```

- 1차 분류와 달리 `tool_choice="required"`로 **반드시 도구를 하나 고르게** 합니다. ([`chat_classify.py#L31-L35`](../../app/ai/api_use/chat_classify.py#L31-L35)) 이미 `get_api`로 걸러진 질문이라 "해당 없음"이 나오면 안 되기 때문입니다.
- `tool_calls`를 읽어야 하므로 체인 끝에 `StrOutputParser()`를 붙이지 않습니다. ([`#L44`](../../app/ai/api_use/chat_classify.py#L44))
- 예상하지 못한 응답이 오면 `QUERY`로 처리합니다. ([`#L52-L54`](../../app/ai/api_use/chat_classify.py#L52-L54))
- 분기: [`chat_classify.py#L20-L27`](../../app/ai/api_use/chat_classify.py#L20-L27)
  - `QUERY` → [`call_sql_pipeline`](../../app/ai/api_use/query/sql_pipeline.py#L9) (자세한 내용은 [`query-pipeline.md`](../query/query-pipeline.md))
  - `ACTION` → [`call_action_pipeline`](../../app/ai/api_use/action/action_pipeline.py#L13-L31) (자세한 내용은 [`action-pipeline.md`](../query/action-pipeline.md))
  - `GENERAL` → [`generate_general_response`](../../app/ai/llm_use/llm_calling_langchain.py#L23-L30)

---

## 5. Action 파이프라인: 함수와 파라미터를 고르는 Tool Calling

분류용 Tool Calling과 달리, 여기서는 LLM이 **실행할 함수와 그 인자(`args`)까지** 골라 줍니다.

### 3-1. 카테고리 분류: [`_classify_category`](../../app/ai/api_use/action/action_pipeline.py#L44-L64)

- 도구 대신 [`CATEGORY_DESCRIPTIONS`](../../app/ai/api_use/action/registry.py#L11-L14)를 프롬프트에 넣고 `StrOutputParser()`로 **텍스트**(`order`/`product`)를 받습니다.
- 자유 텍스트라서 결과가 [`ACTION_CATEGORIES`](../../app/ai/api_use/action/registry.py#L26-L29)에 없으면 `None`을 돌려주는 검증을 둡니다. ([`#L59-L62`](../../app/ai/api_use/action/action_pipeline.py#L59-L62))
- 카테고리를 먼저 나누는 이유는, 해당 카테고리의 `ACTION_LIST`만 LLM에 넘겨 프롬프트를 줄이기 위해서입니다. ([`registry.py#L31-L32`](../../app/ai/api_use/action/registry.py#L31-L32))

### 3-2. 함수 선택과 파라미터 추출: [`get_action_name`](../../app/ai/api_use/action/registry.py#L63-L80)

```py
llm_with_actions = _llm.bind_tools(action_list)           # 카테고리의 ACTION_LIST
chain = prompt | llm_with_actions
response = chain.invoke({"user_message": user_message})

if not response.tool_calls:                               # 필수 파라미터 부족 등
    return None, response.content                         # LLM의 안내 문구를 그대로 반환
action_call = response.tool_calls[0]
return action_call["name"], action_call["args"]           # 예: "place_order", {"product_id": 1, "quantity": 5}
```

- 시스템 프롬프트에서 "파라미터가 불명확하면 함수를 호출하지 말고 필요한 정보를 안내하라"고 지시합니다. ([`#L66-L68`](../../app/ai/api_use/action/registry.py#L66-L68)) 그래서 도구를 고르지 않았을 때 `response.content`에 사용자에게 보여 줄 안내 문구가 들어 있습니다.

### 3-3. 실행: [`execute_action`](../../app/ai/api_use/action/registry.py#L47-L52)

- 각 모듈의 `HANDLERS`([`order_actions.py#L80`](../../app/ai/api_use/action/order_actions.py#L80), [`product_actions.py#L108`](../../app/ai/api_use/action/product_actions.py#L108))를 [`_ACTION_HANDLERS`](../../app/ai/api_use/action/registry.py#L41-L44)로 합쳐 두고, LLM이 고른 이름으로 핸들러를 찾아 `args`와 함께 실행합니다.
- 핸들러는 기존 서비스 계층(예: `order_service.cancel_order`)을 그대로 호출합니다. 강의자료에서 말한 "INSERT/UPDATE/DELETE는 SQL을 생성하지 않고 기존 API를 쓴다"는 원칙입니다.

---

## 6. OpenAI SDK와 LangChain 비교 (이 프로젝트 기준)

| 구분 | OpenAI SDK (`llm_calling_simple.py`) | LangChain (`llm_calling_langchain.py` 외) |
|---|---|---|
| LLM 객체 | `OpenAI()` 클라이언트 하나에 매 요청마다 `model=` 지정 | `ChatOpenAI(...)` / `ChatOllama(...)` 객체를 용도별로 생성 |
| 프롬프트 | `messages=[{"role": ...}]` 딕셔너리 | `ChatPromptTemplate.from_messages([...])` + `{변수}` |
| 호출 | `client.chat.completions.create(...)` | `chain.invoke({...})` |
| 응답 추출 | `response.choices[0].message.content` | `StrOutputParser()` |
| Tool 전달 | 요청마다 `tools=TOOLS, tool_choice="auto"` | `llm.bind_tools(TOOLS)` 한 번 |
| Tool 결과 | `tool_calls[0].function.name` (속성) | `tool_calls[0]["name"]`, `["args"]` (dict) |
| 모델 교체 | 다른 회사 SDK로 코드 전체를 다시 작성 | `ChatOllama`처럼 객체만 교체 |

### 용도별 LLM 설정

| 용도 | 객체 | temperature | 위치 |
|---|---|---|---|
| 일반 대화 | `llm_chat` | 0.5 | [`llm_calling_langchain.py#L14-L20`](../../app/ai/llm_use/llm_calling_langchain.py#L14-L20) |
| 1차 분류 | `llm_classify` | 0 | [`llm_calling_langchain.py#L33-L37`](../../app/ai/llm_use/llm_calling_langchain.py#L33-L37) |
| 참고 데이터 기반 응답 | `llm_response` | 0.3 | [`llm_calling_langchain.py#L49-L53`](../../app/ai/llm_use/llm_calling_langchain.py#L49-L53) |
| 민감정보 응답 (sLLM) | `llm_response_llama` | 0.3 | [`llm_calling_langchain.py#L97-L100`](../../app/ai/llm_use/llm_calling_langchain.py#L97-L100) |
| 2차 분류 | `_llm_classify` | 0 | [`chat_classify.py#L31-L35`](../../app/ai/api_use/chat_classify.py#L31-L35) |
| Action 카테고리 분류 | `_llm_classify` | 0 (`max_tokens=20`) | [`action_pipeline.py#L36-L41`](../../app/ai/api_use/action/action_pipeline.py#L36-L41) |
| Action 함수 선택 | `_llm` | 0 | [`registry.py#L55-L59`](../../app/ai/api_use/action/registry.py#L55-L59) |

분류와 함수 선택처럼 **결과가 일정해야 하는 작업은 0**, 자연스러운 문장이 필요한 응답 생성은 0.3~0.5로 둡니다.
