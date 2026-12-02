# P1. order-service: 주문 API 마이크로서비스

OMS의 핵심인 주문 접수·상태 관리를 Rust로 만든 HTTP 서비스다. "고성능 마이크로서비스"라는 영상의 관련성 기준에 해당한다.

**스택:** `tokio`, `axum`, `sqlx`(PostgreSQL), `serde`, `thiserror`, `tracing`

## 마일스톤

| M | 기간 | 목표 | 완료 기준 |
|---|---|---|---|
| M1 | 1주 | 뼈대: `axum` 서버, `GET /health`, 설정 로딩, `tracing` 로그 | `curl localhost:3000/health` → 200 |
| M2 | 1주 | 주문 생성·조회 API, PostgreSQL 연동(`sqlx` 마이그레이션), `docker-compose.yml` | 통합 테스트에서 생성 → 조회 왕복 성공 |
| M3 | 1~2주 | **상태 머신:** Created → Allocated → Shipped → Delivered / Cancelled. 잘못된 전이는 컴파일 시점(typestate 패턴) 또는 도메인 에러로 막는다 | 잘못된 전이마다 테스트가 있다 |
| M4 | 1주 | **멱등성:** `Idempotency-Key` 헤더로 같은 요청이 두 번 와도 주문은 한 건만 생긴다. 동시 요청 경쟁 조건도 처리한다 | 같은 키로 동시 요청 100개 → 주문 1건 |
| M5 | 1주 | **이벤트 발행:** Transactional Outbox 패턴으로 상태 변경 이벤트를 저장하고 백그라운드 task가 발행한다 | DB 커밋과 이벤트 저장이 원자적이다 |
| M6 | 1주 | 부하 측정(`oha` 등)과 README 정리: 처리량, p99 지연, 병목 분석 | README에 수치와 그래프 |

## 면접에서 설명할 수 있어야 하는 것

- 왜 상태를 enum/typestate로 표현했는가? 실무에서 문자열 상태 컬럼을 쓸 때 실제로 생겼던 문제는?
- 멱등성 키를 DB 유니크 제약으로 처리했는가, 락으로 처리했는가? 그 이유는?
- Outbox 없이 "DB 저장 후 메시지 발행"을 하면 어떤 장애 시나리오가 생기는가?
