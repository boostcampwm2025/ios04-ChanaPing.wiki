> 작성자: 박하연  
> 관련 PR: https://github.com/boostcampwm2025/ios04-ChanaPing/pull/243

## 문제 : 키 입력 시 한글 분리 이슈

https://github.com/user-attachments/assets/9d36a106-cd3d-49d8-8472-c0159489e490


### 원인 분석
- IME(입력기) 조합 흐름 끊김
    - 한글은 자음과 모음이 합쳐져 하나의 글자를 만드는 **조합형 문자**
    - iOS의 입력기(IME)는 사용자가 'ㅇ', 'ㅏ'를 입력하는 동안 이들을 임시 버퍼에 들고 있으면서 '아'라는 글자로 합치는 과정을 거침
    - **Store와 View 사이의 데이터 순환**에서 문제 발생:
        1. 사용자가 'ㅇ'을 입력
        2. `onChange`가 동작하고 **Store로 데이터** 보냄
        3. Store에서 새로운 `State`를 생성하고 다시 **View로 데이터**를 내려줌
        4. `TextEditor`는 Store로부터 **새로운 문자열**을 주입받음
        5. 이때 시스템은 **외부에서 텍스트가 수정**되었다고 판단하여, 입력기가 관리하던 **조합 버퍼를 초기화**
        6. 결국 조합 중이던 글자가 확정되어 버리고, 다음 글자는 새로운 글자로 시작되어 자음과 모음이 낱개로 나열

```swift
struct MessageTextEditor: View {
    @Binding private var text: String
    @FocusState private var isFocused: Bool

    init(text: Binding<String>, ...) {
        self._text = text
    }

    var body: some View {
        // TextEditor는 로컬 상태인 $localText를 직접 바인딩
        TextEditor(text: $text)
            .focused($isFocused)
            .onChange(of: text) { _, newValue in
                if newValue.contains("\n") {
                    text = newValue.replacingOccurrences(of: "\n", with: "")
                    isFocused = false
                    return
                }
                if newValue.count > maxCount {
                   text = String(newValue.prefix(maxCount))
                   }
                }
        }
```

### 해결

해결: 로컬 상태(localText) 도입
    - 내부에 로컬 @State를 두어 Store 상태와 TextEditor의 입력 상태를 직접 연결하지 않게 함

```swift
struct MessageTextEditor: View {
    @Binding private var text: Strin
    @State private var localText: String = ""

    init(text: Binding<String>, ...) {
        self._text = text
        // 초기값을 로컬 상태에 복사
        self._localText = State(initialValue: text.wrappedValue)
    }

    var body: some View {
        // TextEditor는 로컬 상태인 $localText를 직접 바인딩
        TextEditor(text: $localText)
            .onChange(of: localText) { _, newValue in
                // 3. 줄바꿈 및 글자수 로직은 로컬에서 먼저 처리
                let filtered = newValue.replacingOccurrences(of: "\n", with: "")
                
                if filtered.count > maxCount {
                    localText = String(filtered.prefix(maxCount))
                } else {
                    localText = filtered
                }
                
                // 4. 최종 정제된 값을 Store(부모 바인딩)로 전달
                // Store에서 값이 돌아오더라도 TextEditor는 localText를 보고 있으므로 
                // IME 조합이 끊기지 않음
                text = localText
                
                // 엔터 처리 (키보드 내리기)
                if newValue.contains("\n") {
                    isFocused.wrappedValue = false
                }
            }
            // 5. 외부(Store)에서 데이터가 변경되었을 때(예: 삭제 버튼)만 로컬 상태 동기화
            .onChange(of: text) { _, newValue in
                if newValue != localText {
                    localText = newValue
                }
            }
    }

```

### 결과

https://github.com/user-attachments/assets/b6a3988f-ae54-4b67-abe8-8dd0afb6c819


