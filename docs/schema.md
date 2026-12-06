# DB 스키마 구조

> **한 줄 요약**: 회원이 상품을 올리고, 상품을 주문하고, 챗봇과 대화합니다.

- DB: PostgreSQL (+ pgvector)
- 모델 정의: [`app/models/__init__.py`](../app/models/__init__.py)
- 테이블 생성: 서버 시작 시 [`app/main.py`](../app/main.py)의 `Base.metadata.create_all()`

## ERD

![ERD](images/erd.png)

> ERD의 테이블명은 단수형(`order`, `member` 등)이지만, 실제 코드의 테이블명은 복수형(`orders`, `members` 등)입니다.

## 관계 한눈에 보기

```
                    ┌──────────┐
          ┌─────────│   회원   │─────────┐
          │         │ members  │         │
          │         └──────────┘         │
       주문한다          │           대화한다
          │           등록한다          │
          ▼              ▼              ▼
     ┌─────────┐    ┌──────────┐    ┌─────────┐
     │  주문   │───▶│   상품   │    │  채팅   │
     │ orders  │무엇을│ products │    │  chats  │
     └─────────┘    └──────────┘    └─────────┘

     ┌───────────┐
     │  사내문서  │   ← 다른 테이블과 연결되지 않음 (RAG용 벡터 저장소)
     │ documents │
     └───────────┘
```

| 관계 | 읽는 법 | 예시 |
|---|---|---|
| members 1 : N orders | 회원 한 명은 주문을 여러 번 할 수 있다 | 철수가 3번 주문 |
| members 1 : N chats | 회원 한 명은 챗봇에게 여러 번 질문할 수 있다 | 철수가 질문 10개 |
| members 1 : N products | 회원 한 명은 상품을 여러 개 등록할 수 있다 | 영희가 상품 5개 판매 |
| products 1 : N orders | 상품 하나는 여러 주문에 담길 수 있다 | 노트북이 20번 팔림 |

반대 방향으로 읽으면 이렇습니다.
- 주문 한 건은 **회원 1명, 상품 1개**에만 속합니다.
- 채팅 한 건은 **회원 1명**에만 속합니다.
- 상품 하나는 **등록한 회원 1명**에만 속합니다.

### ERD 기호 읽는 법

```
──┼   딱 1개            (members, products 쪽)
──○<  0개 이상 여러 개   (orders, chats, products 쪽)
```

### `_id`로 따라가기

```
orders #101
 ├─ member_id = 1   →  members #1 (철수)
 └─ product_id = 7  →  products #7 (노트북)

products #7
 └─ member_id = 2   →  members #2 (영희, 판매자)
```

이 주문은 "**철수가 영희의 노트북을 샀다**"는 뜻입니다.

## 테이블 상세

모든 테이블에는 `del_yn`(삭제 여부)과 `created_at`(생성 시각)이 공통으로 있습니다.

### members (회원)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | Integer | PK | 회원 ID |
| email | String | NOT NULL, UNIQUE | 이메일 (로그인 ID) |
| password | String | NOT NULL | 비밀번호 (해시) |
| name | String | | 이름 |
| age | Integer | | 나이 |
| del_yn | String(1) | NOT NULL, 기본 `N` | 삭제 여부 |
| created_at | DateTime | 기본 현재 시각(UTC) | 가입 시각 |

### products (상품)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | Integer | PK | 상품 ID |
| member_id | Integer | FK → members.id, NOT NULL | 상품을 등록한 회원 (판매자) |
| name | String | NOT NULL | 상품명 |
| category | String | NOT NULL | 카테고리 |
| price | Float | NOT NULL | 가격 (원) |
| stock | Integer | NOT NULL, 기본 0 | 재고 |
| del_yn | String(1) | NOT NULL, 기본 `N` | 삭제 여부 |
| created_at | DateTime | 기본 현재 시각(UTC) | 등록 시각 |

### orders (주문)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | Integer | PK | 주문 ID |
| member_id | Integer | FK → members.id, NOT NULL | 주문한 회원 |
| product_id | Integer | FK → products.id, NOT NULL | 주문한 상품 |
| quantity | Integer | NOT NULL | 주문 수량 |
| del_yn | String(1) | NOT NULL, 기본 `N` | 삭제(취소) 여부 |
| created_at | DateTime | 기본 현재 시각(UTC) | 주문 시각 |

주문 한 건에는 상품이 하나만 담깁니다.

### chats (채팅)

| 컬럼 | 타입 | 제약 | 설명 |
|---|---|---|---|
| id | Integer | PK | 채팅 ID |
| member_id | Integer | FK → members.id, NOT NULL | 질문한 회원 |
| request | String | NOT NULL | 사용자 질문 |
| response | String | NOT NULL | AI 응답 |
| del_yn | String(1) | NOT NULL, 기본 `N` | 삭제 여부 |
| created_at | DateTime | 기본 현재 시각(UTC) | 질문 시각 |

질문과 응답을 한 행에 함께 저장합니다. ERD에 있는 `created_time` 컬럼은 코드에 없고, `created_at` 하나만 씁니다.

### documents (사내 문서)

직접 정의한 모델이 아닙니다. [`app/ai/rag/vector_store.py`](../app/ai/rag/vector_store.py)의 `PGVector`(collection `documents`)가 아래 두 테이블을 자동으로 만듭니다.

| 테이블 | 역할 |
|---|---|
| langchain_pg_collection | 컬렉션 목록 |
| langchain_pg_embedding | 실제 데이터: `id`, `collection_id`, `embedding`(vector), `document`(text) |

챗봇이 사내 문서를 검색해 답할 때(RAG) 사용합니다.

## 알아둘 점

- **소프트 삭제**: 행을 지우지 않고 `del_yn = 'Y'`로 표시합니다. 조회할 때는 `WHERE del_yn = 'N'` 조건을 넣어야 합니다.
- **마이그레이션 없음**: `create_all()`은 없는 테이블만 만듭니다. 모델을 고쳐도 이미 있는 테이블에는 반영되지 않습니다.
- **LLM용 스키마 설명이 따로 있음**: [`app/ai/api_use/query/schema_context.py`](../app/ai/api_use/query/schema_context.py)에 같은 구조가 CREATE TABLE 문으로 한 번 더 적혀 있습니다. 챗봇이 SQL을 만들 때 LLM에 넘겨주는 설명입니다.
  - `password`는 일부러 뺐습니다.
  - `members`, `orders`, `chats`는 로그인한 회원 자신의 데이터만 조회되도록 제한됩니다.
  - 모델을 수정하면 이 파일도 손으로 함께 고쳐야 합니다.
