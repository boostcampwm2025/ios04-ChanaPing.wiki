> 작성자: 송지연

## Task 프로퍼티 사용 고민 정리 _동시성 설계 관련
### 1. 배경
- Store.send(intent:)에 `@MainActor + async`를 붙여서 사용
  - View에서 `Task { await store.send(…) }`로 호출
  - 내부에서는 AsyncStream<Action>을 반복하며 상태 업데이트
- send에서 async를 떼고 View에서는 동기로 동작하는 것처럼 호출하도록 할 지 고민이 생김.

### 2. 고민 내용
- **send(intent:)인 경우 (async 떼는 방법)**
  - **비구조적 동시성**
  - send 안에서 Task { … }를 만드는 방식
  - task 프로퍼티를 사용하여 내부적으로 관리할 수 있지만 이렇게만 사용하면 View와 Store 사이의 life-cycle 관계가 애매해질 우려가 있음.
  - Task가 언제 끝나는지, 누가 취소하는지 추적이 어려워짐.
- **send(intent:) async인 경우**
  - **구조적 동시성**
  - View에서 지나치게 Task { … }를 많이 사용하게 되어 코드가 복잡해짐.
  - View와 Store의 life-cycle을 함께 관리하며 가져갈 수 있음.

### 3. 결론
send(intent:) async로 사용하되, 네트워크/실시간 스트림과 같은 무거운 일은 Store 내부의 Task 프로퍼티를 활용하여 관리하는 방향으로 판단.

#### Store 안에 Task 프로퍼티를 두는 이유
- 현재 서비스 기획에 따르면 지도 화면에서 메시지가 **실시간으로 계속 갱신되어야** 함. (폴링, WebSocket, SSE 등의 방식 고려중)
- 이를 View 단의 .task {}만으로 관리할 경우 View가 사라졌다가 다시 등장할 때, 새로운 Task가 또 만들어져서 **중복 요청/중복 스트림 구독**이 발생할 우려가 존재.
  - 어느 시점에 어떤 스트림에 살아있는지 추적이 어려움

#### 현재 채택하고자 하는 패턴
```swift
final class MapStore: Store {
    private var messageStreamTask: Task<Void, Never>?

    func action(intent: Intent) -> AsyncStream<Action> {
        AsyncStream { continuation in
            switch intent {
            case .onAppear:
                // 기존 스트림 정리
                messageStreamTask?.cancel()

                messageStreamTask = Task {
                    // 서버와의 스트림 연결 / 폴링 루프
                    // for await event in messageStream {
                    //     continuation.yield(.setMessages(newMessages))
                    // }
                }

            case .onDisappear:
                messageStreamTask?.cancel()
                messageStreamTask = nil
                continuation.finish()
            ...
```
- View에서는 단순히 onAppear/onDisappear Intent만을 던짐.
- 실시간 메시지 요청이 몇 개 돌고 있는지에 대한 책임은 Store 한 곳으로 수렴하게 됨.
- messageStreamTask 프로퍼티를 갖고 있을 시 새로 시작하기 전에 항상 cancel() 호출 가능 -> **중복 요청 방지**
  - 화면이 내려갈 때도 .onDisappear로 한번에 정리 가능

#### 구조적 동시성 vs 비구조적 동시성 관점에서의 정리
- SwiftUI View.task { … } 사용:
  - **구조적 동시성**: View의 생명주기와 같이 움직임.
  - View가 사라질 경우 Task도 자동으로 캔슬 -> UI 생명주기를 기반으로 하는 단순한 일회성 작업에 적합
    - 예) 화면 진입 시 단발성 로딩 1회
- Task { … } + Store 안의 Task 프로퍼티 사용:
  - **의도적으로 관리하는 비구조적 동시성**
  - Store가 스스로의 역할 내에서 오래 진행되는 무거운 작업(스트림, 반복 폴링 등)을 붙잡고 관리함.
    - 현재의 서비스 기획에서 요구되는, 지도 화면이 보여지는 동안 계속 유지해야 하는 실시간 흐름 작업을 관리하는 데에 적합
  - 생성 시점과 취소 시점을 **명시적으로 Intent 내부에서 정의해주어야** 함.