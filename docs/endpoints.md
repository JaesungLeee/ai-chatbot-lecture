# API 엔드포인트

> **한 줄 요약**: `main.py`가 라우터를 앱에 등록하고, `routers/` 아래 각 파일이 URL 경로와 처리 함수를 정의합니다.

- 프로젝트 구조: [`structure.md`](structure.md)
- 아키텍처: [`architecture.md`](architecture.md)
- 라우터 등록: [`app/main.py`](../app/main.py)
- 라우터 정의: [`app/routers/`](../app/routers/)

## 요청 흐름

```
uvicorn app.main:app → main.py의 app → include_router로 등록된 라우터 → @router 핸들러 함수 → (services / ai 모듈)
```

## 1. 라우터 등록: `app/main.py`

```python
app = FastAPI(title="AI Agent API", lifespan=lifespan)

app.include_router(member.router)
app.include_router(product.router)
app.include_router(order.router)
app.include_router(chat.router)
app.include_router(document.router)
```

`include_router`로 등록한 라우터만 실제 URL로 노출됩니다.

## 2. 경로 정의: `app/routers/*.py`

각 파일은 `APIRouter(prefix=...)`로 공통 경로를 정하고, `@router.get/post/...` 데코레이터로 세부 경로와 처리 함수를 연결합니다.
최종 URL은 prefix와 데코레이터 경로를 합친 값입니다. 예: `/members` + `/login` → `POST /members/login`

| 라우터 | prefix | 엔드포인트 |
|---|---|---|
| [`member.py`](../app/routers/member.py) | `/members` | `POST /signup`, `POST /login`, `GET /me` |
| [`product.py`](../app/routers/product.py) | `/products` | `POST ""`, `GET ""`, `PUT /{product_id}` |
| [`order.py`](../app/routers/order.py) | `/orders` | `POST ""`, `GET /me`, `DELETE /{order_id}` |
| [`chat.py`](../app/routers/chat.py) | `/chats` | `POST ""`, `GET /reducer`, `GET /streaming` |
| [`document.py`](../app/routers/document.py) | `/documents` | `POST ""`, `GET ""`, `PUT /{chunk_id}` |

## 참고

- 서버 실행 후 `http://localhost:8000/docs`(Swagger UI)에서 전체 엔드포인트를 확인하고 직접 호출해 볼 수 있습니다.
