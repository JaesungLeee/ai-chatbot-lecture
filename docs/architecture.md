# 아키텍처

> **한 줄 요약**: FastAPI 계층형 구조(Router → Service → Model) 위에 AI 계층(`app/ai/`)을 얹은 구조입니다.

- 프로젝트 구조: [`structure.md`](structure.md)
- API 엔드포인트: [`endpoints.md`](endpoints.md)
- DB 스키마: [`schema.md`](schema.md)
- LLM 호출 · 질의 분류 · Tool Calling: [`llm-calling.md`](llm/llm-calling.md)
- Query(Text-to-SQL) 파이프라인: [`query-pipeline.md`](query/query-pipeline.md)
- Action(기존 API 활용) 파이프라인: [`action-pipeline.md`](query/action-pipeline.md)

## 전체 도식

```
                         HTTP 요청
                            │
                  ┌─────────▼─────────┐
 진입/조립         │  main.py          │  앱 생성, 라우터 등록, 테이블 생성
                  └─────────┬─────────┘
                  ┌─────────▼─────────┐
 표현 계층         │  routers/         │  URL 매핑, 요청/응답 변환
 (Presentation)   │  schemas/ (DTO)   │  Pydantic 검증
                  │  dependencies.py  │  DB 세션·인증 사용자 주입
                  └───┬───────────┬───┘
         일반 API     │           │  /chats, /documents
                  ┌───▼────┐  ┌───▼──────────────────────┐
 비즈니스 계층     │services│◀─│  ai/  (AI 오케스트레이션) │
                  └───┬────┘  └───┬──────────────┬───────┘
                  ┌───▼───────────▼────┐   ┌──────▼─────────────┐
 데이터 계층       │ models/ + database │   │ 외부 인프라         │
                  │ (SQLAlchemy ORM)   │   │ OpenAI · Ollama    │
                  └─────────┬──────────┘   │ Redis · pgvector   │
                            ▼              └────────────────────┘
                      PostgreSQL
```

## 계층별 역할

| 계층 | 위치 | 역할 |
|---|---|---|
| 진입·조립 | `main.py` | `.env` 로드, FastAPI 앱 생성, 라우터 등록, `create_all()`로 테이블 생성, 종료 시 checkpointer 정리 |
| 표현 | `routers/`, `schemas/` | URL과 핸들러 연결, 요청·응답을 Pydantic DTO로 검증 |
| 의존성 주입 | `dependencies.py` | `get_db`(요청마다 세션 열고 닫기), `get_current_member`(JWT 디코드 후 회원 조회)를 `Depends()`로 주입 |
| 비즈니스 | `services/` | 재고 차감·주문 생성(`order_service`), 상품 등록·수정(`product_service`), JWT 발급(`auth`) |
| 데이터 | `models/`, `database.py` | ORM 엔티티, 엔진·세션 팩토리 |
| AI | `ai/` | 질문 분류(`llm_use`), RAG·캐시(`rag`), Text-to-SQL·액션 실행(`api_use`), 그래프 오케스트레이션(`langgraph`) |

## 흐름

### 일반 API (예: 주문 생성)

```
POST /orders
 → routers/order.py  create_order()        # Depends로 db, current_member 주입
 → services/order_service.place_order()     # 재고 검사·차감, Order 생성, commit
 → models.Order / Product                   # ORM → PostgreSQL
 ← semantic_cache.flush_by_member()         # 주문 변경 → 해당 사용자 캐시 무효화
```

### 챗봇 (`POST /chats`)

```
POST /chats
 → routers/chat.py  create_chat()
 → 시맨틱 캐시 조회 (Redis) ── 히트 → 캐시된 응답 반환
 → 1차 분류 (llm_use)
     ├─ get_api        → 2차 분류 (api_use/chat_classify)
     │                     ├─ QUERY   → Text-to-SQL (query/) → PostgreSQL
     │                     ├─ ACTION  → 액션 실행 (action/) → services/ 재사용
     │                     └─ GENERAL → 일반 응답
     ├─ get_my_profile → 회원정보 + sLLM(Ollama) 응답
     ├─ get_policy     → 문서 검색(pgvector) + LLM 응답 (RAG)
     └─ 그 외          → 일반 응답
 → 캐시 저장, chats 테이블에 대화 기록
```

같은 흐름의 LangGraph 버전(`ai/langgraph/main_graph.py`)도 있으며, `chat.py`의 주석을 바꿔 전환합니다.
