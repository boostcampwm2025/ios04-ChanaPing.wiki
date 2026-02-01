> 작성자: 박하연  
> 관련 PR: https://github.com/boostcampwm2025/ios04-ChanaPing/pull/275

## Time line 기능 : 저장된 기록을 타임라인 형식으로 모아보는 기능

### Time line 뷰
https://github.com/user-attachments/assets/d89f013a-e028-4bbc-86a3-e00eeb6e19b0


### 장소 없는 그룹 메시지 -> Time line 하프모달 뷰
https://github.com/user-attachments/assets/b9356fcf-9a2d-436e-8bf3-416ebde80b04


### 메시지 없을 때 Time line 뷰

<img width="351" height="697" alt="image" src="https://github.com/user-attachments/assets/970200e0-2a11-4d5d-a5fc-89d2ecd52d24" />


## Time line UI 전체 구조 설계

- 조립식 UI로 설계
    - **각 뷰가 하나의 책임만 가지도록** 분리
    - 상위 뷰가 **레고처럼 조립**하는 구조

### 뷰 설명

- `TimelineListView`
    - 화면 틀 담당: 상단 고정 헤더 + 스크롤 컨텐츠 배치
- `content`
    - 스크롤되는 리스트 영역 담당
    - 월별 섹션, row 반복, footer를 조립
- `MessageTimelineGrouper` (Domain)
    - **월별 그룹핑/정렬 정책** 담당 (UI에서 if/정렬 로직 제거)
- `TimelineSectionHeaderView`
    - 섹션 헤더 표현
        - en: Jan 2026
        - ko: 1월 2026년
- `TimelineRowView`
    - 한 row를 구성하는 인디케이터 + 카드 조립
- `TimelineIndicatorView`
    - 타임라인 선/노드 렌더링
- `MessageBoxView`
    - 카드(메시지 본문 + 메타 정보) 렌더링
- `footer`
    - 리스트 종료 시그널 담당

### 장점

- 수정 범위가 좁아짐 (예: 카드 디자인 변경 → `MessageBoxView`만 수정)
- 기능 확장이 쉬움 (예: “즐겨찾기” 버튼 추가 → Row에만 삽입)
- 테스트/프리뷰가 쉬움 (각 뷰 단독 Preview 가능)

### 단점

- 파일이 많아짐

---

## MessageBoxView 에 따른 TimelineIndicatorView height 동적 대응

### 로직

- `PreferenceKey + GeometryReader`로 카드 height 측정
- Row에서 인디케이터 height를 명시적으로 계산
- 인디케이터는 메시지 박스 높이에 비례하여 특정 배수만큼 길게 그리기
    
    ```swift
    indicatorHeight = max(cardHeight * 1.3, 120)
    ```
    

## PreferenceKey + GeometryReader 로 메시지 박스 높이 구하기

### PreferenceKey

```swift
struct HeightPreferenceKey: PreferenceKey {
    static var defaultValue: CGFloat = 0
    static func reduce(value: inout CGFloat, nextValue: () -> CGFloat) {
        value = max(value, nextValue())
    }
}
```

- 기본적인 SwiftUI 데이터 흐름
    - 부모 → 자식: `@State`, `@Binding`, `Environment` 등으로 내려보냄 (Top-down)
    - 자식 → 부모: 직접 값을 올리는 방식이 기본 제공되지 않음
- `[PreferenceKey](https://developer.apple.com/documentation/swiftui/preferencekey)` : **자식 View의 값을 부모 View로 올려 보내는 채널**
    - SwiftUI가 제공하는 공식적 “역방향 전달” 메커니즘

- **PreferenceKey 원리 : Publisher-Subscriber에 가까운 흐름**
    - 자식 뷰가 `.preference(key:value:)`로 값을 “게시(post)”
    - 부모 뷰가 `.onPreferenceChange(...)`로 그 값을 “구독(subscribe)”

**Reference**

- Apple Developer Documentation: [`PreferenceKey`](https://developer.apple.com/documentation/swiftui/preferencekey), [`[View.preference(key:value:)](https://developer.apple.com/documentation/swiftui/view/preference(key:value:))`](https://developer.apple.com/documentation/swiftui/view/preference(key:value:)), [`[View.onPreferenceChange](https://developer.apple.com/documentation/swiftui/view/onpreferencechange(_:perform:))`](https://developer.apple.com/documentation/swiftui/view/onpreferencechange(_:perform:))

### GeometryReader

```swift
extension View {
    func readHeight(_ onChange: @escaping (CGFloat) -> Void) -> some View {
        background(
            GeometryReader { proxy in
                Color.clear
                    .preference(key: HeightPreferenceKey.self, value: proxy.size.height)
            }
        )
        .onPreferenceChange(HeightPreferenceKey.self, perform: onChange)
    }
}
```

- `GeometryReader` : 현재 View가 레이아웃 시스템에서 **실제로 차지한 크기/좌표**를 런타임에 읽을 수 있게 해줌
    - `proxy.size.height` → 해당 뷰의 “실제 계산된 높이”
    - 텍스트 길이, 폰트, 패딩, 줄바꿈 등으로 인해 **동적으로 변하는 결과값을 알 수 있게됨**

**Reference**

- Apple Developer Documentation: `GeometryReader`, `GeometryProxy`

```swift
MessageBoxView(message: message)
  .readHeight { newHeight in
      if newHeight > 0, abs(newHeight - messageBoxHeight) > 0.5 {
          messageBoxHeight = newHeight
      }
  }
```

### 동적 높이 계산 흐름

- 문제
    - `GeometryReader`로 “자식 뷰 높이”는 알 수 있음
    - 그런데 그 값을 **부모 뷰의 State로 직접 올릴 방법**이 기본적으로 없음
- 해결
1. 측정 : 자식 background에 `GeometryReader`를 붙여 실제 높이를 측정
2. 전달 : 측정한 높이를 `.preference(...)`로 게시
3. 반영 : 부모가 `.onPreferenceChange`로 받아 `@State`에 저장

- 동작 순서
1. SwiftUI가 `MessageBoxView`를 레이아웃 배치함
2. `MessageBoxView`의 background에 있는 `GeometryReader`가 **배치 결과**를 받음
3. `proxy.size.height`로 최종 높이를 계산해 `.preference`로 게시
4. 부모(`TimelineRowView`)는 `.onPreferenceChange`에서 새 값을 수신
5. `cardHeight` state 업데이트
6. state가 바뀌었으니 `TimelineRowView`가 다시 렌더링됨
7. `indicatorHeight = cardHeight * 1.3`이 재계산되고, 인디케이터 높이가 업데이트됨

### 결과

- 카드가 커질수록 인디케이터도 함께 커짐
- 타임라인 선이 끊기지 않고 자연스럽게 연결됨

---

## **TimestampFormatter 설계 (24시간 기준 relative / absolute 전환)**

```swift
MessageTimestampFormatter.string(from: message.createdAt)
```

- View는 정책을 모르고, formatter 내부에서 판단하도록 설계 (SRP 준수)

### 정책

- 24시간 이내 → `RelativeDateTimeFormatter` (“2 hours ago”)
- 24시간 초과 → `Date.FormatStyle` (“Oct 12”)

---

## TimelineListView를 전체 뷰 / 하프 모달 뷰로 분리하지 않은 이유 + 해결 방법

### 고민

- TimelineListView는 두 곳에서 사용 예정
    1. 메인 탭 → 전체 타임라인 뷰
    2. 지도 화면 → 메시지 묶음 클릭 시 하프 모달 타임라인
- 두 경우의 차이점
    - **콘텐츠(타임라인 리스트)**: 동일
    - **UI 크롬(header / footer / toolbar / 편집 버튼)**: 다름

⇒ 파일을 분리하지 않기로 결정

### 파일을 완전히 분리하지 않은 이유

- 타임라인 Section/Row UI는 **완전히 동일**
- 파일을 분리하면 동일한 UI 로직 중복
    - == 수정 시 두 파일을 동시에 관리해야 함 (관리포인트 늘어남, 유지보수성 최악~)

### 해결

- TimelineListView 재사용 + Configuration 분리

**핵심**

- View는 하나
- “어떤 UI 요소를 보여줄지”만 Configuration으로 제어

```swift
structConfiguration:Equatable {
var showsHeader:Bool
var showsFooter:Bool
var showsToolbarTitle:Bool
var showsEditButton:Bool

staticlet full=Configuration(
        showsHeader:true,
        showsFooter:true,
        showsToolbarTitle:true,
        showsEditButton:true
    )

staticlet bottomSheet=Configuration(
        showsHeader:false,
        showsFooter:false,
        showsToolbarTitle:false,
        showsEditButton:false
    )
}
```

```swift
TimelineListView(
    store: store,
    configuration: .full  // 전체 화면
)

TimelineListView(
    store: store,
    configuration: .bottomSheet  // 하프 모달
)
```

### View 책임 분리 기준

책임 | 담당
-- | --
메시지 목록, 삭제, 편집 상태 | TimelineListStore
헤더/푸터/툴바 표시 여부 | TimelineListView.Configuration
하프 모달 detent / drag indicator | MapView(sheet)

---

## 일반 그룹 메시지 타임라인 뷰 하프 모달 연결 (Map → Timeline)

- MapStore에서 `tapNoPlaceMarker([Message])` 발생
- `selectedNoPlaceMessages` 상태 갱신
- MapView에서 해당 상태를 트리거로 `sheet` 표시
- 하프 모달에서는 TimelineListView를 **bottomSheet 설정**으로 사용

```swift
.sheet(
    isPresented:Binding(
        get: { store.state.selectedNoPlaceMessages.isEmpty==false },
        set: { isPresentedin
if!isPresented {
Task {await store.send(intent: .dismissNoPlaceTimeline) }
            }
        }
    )
) {
TimelineListView(
        store:TimelineListStore(
            initialMessages: store.state.selectedNoPlaceMessages
        ),
        configuration: .bottomSheet
    )
    .presentationDetents([.medium, .large])
    .presentationDragIndicator(.visible)
}
```

