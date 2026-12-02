# 1단계: 백엔드 개발자의 Rust 20% (4주)

영상의 원칙: **전부 배우지 말고, 내 분야에 필요한 20%만 1달 안에 끝낸 다음 바로 만든다.**

백엔드(분산 시스템·API 서버) 트랙에서 영상이 꼽은 핵심은 **async Rust, Tokio 런타임, 트레이트 시스템, 직렬화/역직렬화(serde)** 다.
borrow checker 심화, FFI, `no_std`, allocator, unsafe, 매크로 작성은 **지금은 건너뛴다.**

## 하루 쓰는 법

1. 그날 읽을 책 절을 읽는다 (30분 이내).
2. 그 주 폴더(`weekN-*/src/main.rs`)에서 미니 과제를 직접 짠다. 예제 코드는 보고 따라 치지 않는다.
3. 컴파일 에러는 끝까지 읽는다. `rustc --explain E0382`처럼 에러 코드 설명도 본다.
4. `../log.md`에 한 줄 남긴다.

```sh
cargo run -p week1-ownership
cargo test -p week3-errors-traits
cargo clippy --workspace
```

---

## Week 1: 소유권과 기본 문법 (`week1-ownership`)

- 읽기: 책 1~4장 (설치, 추리 게임, 기본 문법, **소유권**)
- Rustlings: `intro` ~ `move_semantics`
- **미니 과제:** 주문번호 문자열 `"ORD-20261203-0001"`을 받아 날짜와 일련번호를 꺼내는 함수 `parse_order_no(&str)`를 만든다. 입력을 `String`으로 받는 버전과 `&str`로 받는 버전을 둘 다 짜 보고 차이를 확인한다.

**자기점검 질문** (코드 없이 말로 답해 보기)
- `let a = String::from("x"); let b = a;` 다음에 `a`를 쓰면 왜 에러일까? 같은 코드를 `i32`로 바꾸면 왜 괜찮을까?
- 함수가 `&str`을 받을 때와 `String`을 받을 때, 호출하는 쪽에서 달라지는 것은?
- `&mut` 참조가 동시에 두 개 있으면 안 되는 규칙은 어떤 버그를 막아 줄까?

## Week 2: 타입으로 도메인 표현하기 (`week2-types`)

- 읽기: 5장(struct), 6장(enum·match), 7장(모듈), 8장(Vec·String·HashMap)
- Rustlings: `structs` ~ `hashmaps`
- **미니 과제:** 주문 상태를 `enum OrderStatus { Created, Allocated, Shipped, Delivered, Cancelled }`로 정의한다. 상태 전이 함수 `fn next(self, event) -> Option<OrderStatus>`를 만들고 잘못된 전이(예: Delivered → Allocated)는 `None`을 돌려준다. 주문 여러 건을 `HashMap<String, Order>`에 담아 상태별 건수를 집계한다.

**자기점검 질문**
- 실무 OMS에서 상태를 문자열 컬럼으로 관리할 때와 Rust enum으로 관리할 때, 컴파일러가 잡아 주는 실수는 무엇일까?
- `match`에서 enum 변형(variant) 하나를 빠뜨리면 어떻게 될까? 그게 왜 유용할까?
- `Option`이 `null`과 다른 점은?

## Week 3: 에러·제네릭·트레이트·테스트 (`week3-errors-traits`)

- 읽기: 9장(에러 처리), 10장(제네릭·트레이트·라이프타임 **기초만**), 11장(테스트), 13장(클로저·이터레이터)
- Rustlings: `error_handling` ~ `iterators`
- **미니 과제:** 주문 CSV 파일을 읽어 `Vec<Order>`로 바꾸는 로더를 만든다.
  - 파싱 실패는 직접 정의한 `enum LoadError`로 돌려주고 `?`로 전파한다.
  - `trait FeePolicy { fn fee(&self, order: &Order) -> u64; }` 구현체 두 개(거리 기반, 무게 기반)를 만든다.
  - `#[cfg(test)]` 단위 테스트 5개 이상: 정상, 빈 줄, 잘못된 숫자, 알 수 없는 상태, 정책별 요금.
  - 집계는 `for` 대신 이터레이터(`filter`, `map`, `sum`)로 한다.

**자기점검 질문**
- `unwrap()`과 `?`는 언제 각각 써도 괜찮을까?
- 트레이트는 Java/Kotlin의 인터페이스와 무엇이 같고 무엇이 다를까?
- 라이프타임 표기(`'a`)가 필요해지는 함수 시그니처는 어떤 모양일까?

## Week 4: 동시성·async·serde (`week4-async`)

- 읽기: 15장(`Box`·`Rc`·`RefCell` 개념만), 16장(스레드·`Arc`·`Mutex`·채널), [Tokio 튜토리얼](https://tokio.rs/tokio/tutorial) Setup ~ Channels
- 의존성 추가: `cargo add tokio --features full -p week4-async`, `cargo add serde --features derive -p week4-async`, `cargo add serde_json -p week4-async`
- **미니 과제:** 주문 이벤트 JSON 여러 건을 받아 처리하는 비동기 파이프라인을 만든다.
  - `#[derive(Serialize, Deserialize)] struct OrderEvent`
  - 생산자 task가 `tokio::sync::mpsc` 채널로 이벤트를 보내고, 소비자 task 3개가 나눠 처리한다.
  - 처리 결과(상태별 건수)는 `Arc<Mutex<HashMap<..>>>`에 모은다.
  - 일부 이벤트에 `tokio::time::sleep`을 넣어 느린 처리를 흉내 내고, 전체 처리 시간이 순차 처리보다 짧은지 확인한다.

**자기점검 질문**
- 스레드와 async task의 차이를 OMS 서버 예로 설명한다면?
- `Rc`를 스레드 간에 넘기려 하면 컴파일러가 막는 이유는?
- async 함수 안에서 `std::thread::sleep`을 부르면 무슨 일이 생길까?

---

## 1단계 종료 기준

- [ ] 주차별 미니 과제 4개가 `cargo test --workspace`, `cargo clippy --workspace`를 경고 없이 통과한다.
- [ ] 자기점검 질문 12개 중 10개 이상을 코드 없이 답할 수 있다.
- [ ] 4주가 지나면 **다 못 했어도** 2단계로 넘어간다. 못 한 항목은 `log.md`에 적어 둔다.
