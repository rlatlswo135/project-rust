# P2. dispatch-engine: 배차·경로 최적화 엔진

TMS의 배차 문제(차량 여러 대, 적재 용량, 배송지 여러 곳)를 푸는 라이브러리와 CLI다. Rust가 강한 **CPU 집약·성능 민감** 영역을 보여 준다.

**스택:** `rayon`(병렬화), `criterion`(벤치마크), `serde`/`serde_json`, `clap`(CLI), `proptest`(속성 기반 테스트, 선택)

## 마일스톤

| M | 기간 | 목표 | 완료 기준 |
|---|---|---|---|
| M1 | 1주 | 문제 모델링: `Depot`, `Vehicle{capacity}`, `Stop{demand, location}`, JSON 입력. 거리 행렬 계산 | 샘플 JSON 3개를 읽고 거리 행렬을 출력한다 |
| M2 | 1주 | 기준 해법: Nearest Neighbor + 용량 제약 | 모든 경로가 용량을 넘지 않는다는 테스트 |
| M3 | 1주 | 개선 해법: 2-opt 지역 탐색. **`criterion`으로 M2 대비 총 거리·실행 시간 비교** | 벤치마크 결과표 |
| M4 | 1주 | `rayon`으로 거리 행렬과 탐색 병렬화. 메모리 할당 줄이기(사전 할당, 슬라이스 재사용) | 배송지 1,000곳 기준 단일 스레드 대비 속도 향상 수치 |
| M5 | 1주 | CLI 완성 + (선택) HTTP 엔드포인트로 노출해 `order-service`의 Allocated 상태와 연결 | `dispatch-engine solve input.json` → 경로 JSON |

## 면접에서 설명할 수 있어야 하는 것

- 최적해가 아니라 휴리스틱을 쓴 이유와, 해의 품질을 어떻게 측정했는가?
- 병렬화 전후의 수치. 병렬화해도 빨라지지 않은 부분과 그 이유는?
- 같은 알고리즘을 Java/Kotlin으로 짰을 때와 비교해 Rust가 유리했던 점과 불편했던 점은?
