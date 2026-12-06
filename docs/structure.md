# 프로젝트 구조

> **한 줄 요약**: FastAPI 쇼핑몰 백엔드(회원·상품·주문) 위에 LLM/RAG/LangGraph 기반 챗봇을 얹은 구조입니다.

- 아키텍처: [`architecture.md`](architecture.md)
- DB 스키마: [`schema.md`](schema.md)
- API 엔드포인트: [`endpoints.md`](endpoints.md)
- 실행 방법: [`README.md`](../README.md)

## 디렉터리 구조

```
app/
├── main.py              # 진입점 (앱 생성, 라우터 등록, 테이블 생성, 종료 처리)
├── database.py          # DB 연결 (SQLAlchemy 엔진/세션)
├── dependencies.py      # 의존성 주입 (DB 세션, JWT 인증 사용자)
├── models/              # DB 엔티티 (member, product, order, chat, document)
├── schemas/             # 데이터 검증 계층 (DTO, Pydantic)
├── routers/             # API 엔드포인트 (member, product, order, chat, document) → endpoints.md
├── services/            # 비즈니스 로직 계층
├── ai/                  # AI 모듈
│   ├── llm_use/         #   LLM 호출 및 질문 분류
│   ├── rag/             #   벡터 검색, 시맨틱 캐시, 대화 메모리
│   ├── api_use/         #   Text-to-SQL(query), 액션 실행(action)
│   ├── langgraph/       #   LangGraph 기반 챗 파이프라인
│   └── langsmith/       #   평가 데이터셋
└── images/              # 설명용 이미지
.env.example             # 환경변수 템플릿 (복사해서 .env 생성)
requirements.txt         # 의존성 목록
```

## 참고

- `.env`는 `.gitignore` 대상이라 저장소에 없습니다. `cp .env.example .env`로 만든 뒤 키 값을 입력합니다.
- `routers/chat.py`는 캐시 조회 → 질문 분류 → 분기 처리까지 라우터 안에서 직접 수행합니다. 다른 라우터와 달리 서비스 계층을 거치지 않습니다.
