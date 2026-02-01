> 작성자: 박하연  
> 관련 PR: https://github.com/boostcampwm2025/ios04-ChanaPing/pull/260

## 문제 : “작성 중 경고 알럿”에서 발생하는 경쟁 상태(Race Condition)로 인해 알럿이 사라졌다가 다시 발생하는 현상

https://github.com/user-attachments/assets/3a6d22ee-91f9-4157-9b78-7611a956fe51



### **증상**

- 뒤로가기 버튼으로 “작성 중 경고 알럿”을 띄운 뒤,
    - **[그대로 나가기] / [머무르기]** 어느 버튼을 눌러도
    - 알럿이 **사라진 직후 동일 알럿이 한 번 더 재표시**되거나,
    - 두 번째로 뜬 알럿이 **버튼 입력 없이 자동 dismiss**되는 현상이 발생.
- 대체로 [그대로 나가기] 만 누르면 잘 발생하지 않는데, [머무르기]를 한 번 누르고 나면 계속 고장나는 상황

### **알럿 레이스 컨디션 발생 원인 분석**

#### 문제 상황

- 메시지 작성 중 뒤로가기 버튼 클릭 시 알럿 표시
- `머무르기 / 그대로 나가기` 선택 후
    - 알럿이 다시 나타났다가 즉시 사라지는 현상 발생

#### 원인 분석

- 현재 알럿 표시 조건은 `store.state.alert != nil`이며, 이를 `.customAlert(alertBinding, ...)`에서 바인딩으로 제어
- 문제는 `alertBinding`의 setter가 `send(.setAlert(...))`를 **Task 기반 비동기**로 전달하는 구조여서, 버튼 탭 시점에서 경쟁 상태 발생 가능

- **알럿 표시 상태를 두 시스템이 동시에 제어**하고 있는 상태
  - Store: `state.alert`
  - SwiftUI: `.customAlert`에 전달되는 `Binding`

이로 인해 다음과 같은 경합이 발생함:

1. Store에서 `state.alert = AlertModel` 설정 → 알럿 표시
2. 사용자가 버튼 클릭 → SwiftUI가 Binding을 `nil`로 설정하며 알럿 dismiss
3. 거의 동시에 Store 내부에서 `resetDraft`, `onClose`, `onDisappear` 등 상태 변경 발생
4. Store의 `alert` 상태가 아직 살아있거나 다시 설정됨
5. SwiftUI가 다음 렌더 사이클에서 알럿을 다시 표시
6. dismiss 타이밍과 충돌하여 즉시 사라지는 현상 발생

**⇒ 알럿 ON/OFF를 Store와 SwiftUI가 동시에 관리하면서 상태 경합(Race Condition)이 발생**

#### 이해를 돕기 위한 동작 흐름도

```mermaid
sequenceDiagram
    participant U as 사용자 (User)
    participant V as MessageComposerView
    participant M as CustomAlertModifier
    participant S as MessageComposerStore (State)

    Note over U, V: [1단계: 알럿 띄우기]
    U->>V: backToolbarButton 클릭
    V->>S: send(.setAlert(AlertModel))
    S->>S: reduce: state.alert = Model
    S-->>V: State 변경 알림 (View Re-render)
    V->>M: alertBinding을 통해 데이터 전달
    M-->>U: 알럿 화면 표시

    Note over U, M: [2단계: 머무르기 클릭]
    U->>M: "머무르기" 버튼 클릭
    M->>M: SwiftUI 내부: isPresented를 false로 변경 시도
    M->>V: alertBinding.set(nil) 호출
    V->>S: send(.setAlert(nil)) [비동기 Task 시작]
    
    Note over V, S: 문제 발생 지점: Store가 상태를 바꾸기 전에 View가 다시 그려짐
    V->>V: State가 아직 변경되지 않음 (state.alert != nil)
    V->>M: 이전 state.alert를 다시 주입
    M->>M: SwiftUI: "데이터가 아직 있네?" -> 알럿 다시 표시
    
    S->>S: (약간의 시차 뒤) reduce: state.alert = nil
    S-->>V: State 변경 알림
    V->>M: alertBinding.set(nil) 반영
    M-->>U: 알럿 최종 소멸
```

---

### **View State + onChange를 이용한 경합 문제 해결**

#### 해결 전략

- 알럿 표시의 **단일 소스(Single Source of Truth)** 를 View로 이동
- Store는 “알럿이 필요하다”는 신호만 전달
- 실제 표시/해제는 View의 `@State`가 전담

#### 1) View에 알럿 전용 State 추가

```swift
@Stateprivatevar presentedAlert:AlertModel?
```

- SwiftUI 알럿 표시 여부는 `presentedAlert`만 기준으로 판단

#### 2) Store → View 동기화 (onChange #1)

```swift
.onChange(of: store.state.alert) { newValuein
guard presentedAlert!= newValueelse { return }
    presentedAlert= newValue
}
```

- Store에서 알럿이 새로 설정될 때만 View 상태로 복사
- 동일한 값일 경우 전파하지 않아 중복 갱신 방지

#### 3) View → Store 동기화 (onChange #2)

```swift
.onChange(of: presentedAlert) { newValuein
guard store.state.alert!= newValueelse { return }
    send(.setAlert(newValue))
}
```

- SwiftUI가 알럿을 dismiss하여 `presentedAlert = nil`이 되면
    
    → Store에도 최종 상태를 반영
    
- dismiss 결과를 “최종 상태”로만 전달하여 재발 방지

#### 결과

- 알럿 표시/해제의 책임이 View 하나로 고정됨
- SwiftUI dismiss 타이밍과 Store 상태 변경이 충돌하지 않음
- 알럿 재등장 및 자동 dismiss 현상 완전히 해소

#### 이해를 돕기 위한 동작 흐름도

```mermaid
sequenceDiagram
    participant U as 사용자 (User)
    participant V as MessageComposerView (@State)
    participant M as CustomAlertModifier
    participant S as MessageComposerStore (State)

    Note over U, S: [1단계: 알럿 표시]
    S->>V: store.state.alert 변경
    V->>V: .onChange(of: store.state.alert) 감지
    V->>V: presentedAlert = newValue (업데이트)
    V->>M: $presentedAlert 바인딩 전달
    M-->>U: 알럿 화면 표시

    Note over U, S: [2단계: 알럿 닫기 (머무르기 클릭)]
    U->>M: "머무르기" 클릭
    M->>V: $presentedAlert.set(nil) 호출
    
    Note right of V: [핵심] @State이므로 즉시 nil로 변경됨
    V->>V: 리렌더링 실행 (presentedAlert가 nil이므로 알럿 소멸)
    
    par 동기화 과정
        V->>V: .onChange(of: presentedAlert) 실행
        V->>S: send(.setAlert(nil)) [비동기 호출]
    end

    Note over V, S: Store가 아직 nil이 아니더라도 <br/>View는 이미 @State(nil)을 보고 있어 안전함
    
    S->>S: (잠시 후) state.alert = nil
    S->>V: State 변경 알림
    V->>V: .onChange(of: store.state.alert) 실행
    V->>V: guard presentedAlert != newValue (이미 nil이므로 중단)
```