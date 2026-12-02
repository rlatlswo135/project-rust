# project_rust: 3단계 Rust 로드맵 (자습판)

**2026-12-03 시작 · 평일 하루 1시간 기준 · 백엔드(OMS/TMS) 트랙.**
Let's Get Rusty(Bogdan)의 "3-step Rust roadmap" 영상을 바탕으로, 부트캠프 없이 혼자 따라갈 수 있게 다시 짰다.

---

## 0. 영상 요약 (한국어)

영상은 약 9분이다. 앞 7분 30초가 로드맵이고, 그 뒤는 유료 멘토링 홍보(설문 작성 → 전략 콜 예약 → 라이브 멘토링 프로그램)다. 로드맵은 세 단계다.

| 단계 | 영상의 핵심 메시지 | 자습판에서 바꾼 점 |
|---|---|---|
| **1. 기초(Fundamentals)** | Rust 전체를 다 배우려 하지 마라. **내 분야에 필요한 20%** 만 익혀서 80%의 생산성을 낸다. 학생들은 **1달 안에** 기초를 끝내고 곧바로 실제 소프트웨어를 만든다. 튜토리얼만 계속 보는 건 효과가 없다. | 백엔드 엔지니어 기준 20%를 고정했다: async/Tokio, 트레이트, serde(직렬화). borrow checker 심화·FFI·`no_std`는 뒤로 미룬다. |
| **2. 포트폴리오(Portfolio)** | 기준은 두 가지다. ① **관련성**: 회사들이 실제로 채용하는 분야(고성능 마이크로서비스, 블록체인·트레이딩 도구, 임베디드)여야 한다. ② **완성도(substance)**: 돌아가기만 해서는 부족하고, 깔끔하고 모듈화된 설계여야 한다. 프로젝트 10개는 필요 없고 **제대로 만든 2~3개**면 된다. 사례로 Apache DataFusion을 쓴 로드밸런서 + 오픈소스 기여, 탈중앙 원장 + 트레이딩 소프트웨어가 나온다. | 내 실무 도메인(물류: 주문·배차)으로 관련성을 확보한다. 프로젝트 2개와 오픈소스 기여 1건으로 구성한다. |
| **3. 네트워크·자기 마케팅** | 가장 많이 건너뛰는 단계다. 아무도 모르면 존재하지 않는 것과 같다. Rust 리크루터와 연결되고, Rust 회사 재직자에게 추천(referral)을 받고, "내가 무엇을 해주는 사람인지"를 바로 보이게 포지셔닝한다. 블로그 1000개를 쓰거나 인플루언서가 될 필요는 없고, 단순하고 효과적인 전략 하나면 된다. | 영상의 "리크루터 네트워크"는 유료 프로그램 상품이다. 자습판에서는 GitHub·블로그·국내 커뮤니티·오픈소스로 대체한다. 영어 부담이 적은 순서로 배치했다. |

> 영상이 소개한 "Rust Career Starter Pack"(설문 작성 시 제공)과 "전략 콜"은 영업 퍼널이다. 이 로드맵을 따르는 데 필요하지 않다.

---

## 1. 전체 일정

| 단계 | 기간(평일 1시간 가정) | 폴더 | 끝났다는 기준 |
|---|---|---|---|
| 0. 환경 준비 | 1일 | 이 문서 §2 | `cargo run -p week1-ownership`가 Hello를 출력한다. |
| 1. 기초 20% | 4주 | [`01-fundamentals/`](01-fundamentals/README.md) | 주차별 미니 과제 4개를 통과하고, 자기점검 질문에 코드 없이 답할 수 있다. |
| 2. 포트폴리오 | 약 3개월 | [`02-portfolio/`](02-portfolio/README.md) | `order-service`와 `dispatch-engine`이 각자의 "완성도 체크리스트"를 통과하고 오픈소스 PR 1건이 머지된다. |
| 3. 네트워크 | 2단계와 **병행**, 이후 계속 | [`03-network/`](03-network/README.md) | 마일스톤마다 공개 기록 1건. 채용 공고 10개를 분석해 포트폴리오에 반영한다. |

- 영상 원칙대로 **1단계는 1달을 넘기지 않는다.** 막힌 개념이 있으면 메모만 남기고 2단계로 넘어간다. 프로젝트를 만들면서 다시 마주치게 된다.
- 3단계는 맨 끝에 몰아서 하지 않는다. 포트폴리오 마일스톤 하나가 끝날 때마다 바로 공개한다.
- 4주마다 [`log.md`](log.md)를 보고 다음 4주의 분량만 조정한다.

---

## 2. 환경 준비 (0단계)

```sh
# 공식 설치 스크립트 (rustup)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup component add clippy rustfmt rust-analyzer

cd ~/Desktop/kims/project_rust/01-fundamentals
cargo run -p week1-ownership
```

- 에디터: VS Code + `rust-analyzer` 확장
- 연습 문제: [Rustlings](https://github.com/rust-lang/rustlings) (`cargo install rustlings`)

## 3. 주요 자료 (한국어 자료가 있으면 그것부터)

| 자료 | 용도 | 언어 |
|---|---|---|
| [The Rust Programming Language 한국어판](https://doc.rust-kr.org) | 1단계 교재 | 한국어 |
| [Rustlings](https://github.com/rust-lang/rustlings) | 1단계 연습 | 영어(짧은 문장) |
| [Rust by Example](https://doc.rust-lang.org/rust-by-example/) | 문법 빠른 참조 | 영어(코드 위주) |
| [Tokio 튜토리얼](https://tokio.rs/tokio/tutorial) | 4주차·포트폴리오 | 영어 |
| *Zero To Production in Rust* (Luca Palmieri) | `order-service` 설계 참고서 | 영어 |

영어 문서는 번역기를 써도 된다. **코드와 에러 메시지는 번역하지 말고 원문 그대로 읽는다.** Rust 컴파일러 에러는 그 자체로 좋은 교재다.

---

## 4. 폴더 구조

```
project_rust/
├── README.md                  ← 이 문서 (로드맵)
├── log.md                     ← 학습 일지 · 4주 회고
├── 01-fundamentals/           ← 1단계: Cargo 워크스페이스
│   ├── Cargo.toml
│   ├── README.md              ← 주차별 계획 · 자기점검 질문
│   ├── week1-ownership/
│   ├── week2-types/
│   ├── week3-errors-traits/
│   └── week4-async/
├── 02-portfolio/              ← 2단계
│   ├── README.md              ← 포트폴리오 기준 · 완성도 체크리스트
│   ├── order-service/         ← P1: 주문 API 마이크로서비스 (OMS)
│   ├── dispatch-engine/       ← P2: 배차·경로 최적화 엔진 (TMS)
│   └── oss-contribution.md    ← P3: 오픈소스 기여 기록
└── 03-network/
    └── README.md              ← 3단계: 공개·연결 전략
```

포트폴리오 프로젝트 두 개는 나중에 **각각 별도 GitHub 저장소**로 분리한다. 저장소 단위로 보여 줘야 채용 담당자가 읽기 쉽다.
# project-rust
