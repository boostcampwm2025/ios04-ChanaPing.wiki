### 1. MessageBubble 레이아웃 조정
#### 1) AS-IS
- 단일 버블(`.flexible`), 회전 버블(`.fixedSize`)의 **동적/고정 레이아웃이 흔들려서** 여백이 많아지거나, 시각적으로 가독성이 떨어졌음.

#### 2) 버블 종류 정리
<img width="596" height="280" alt="버블 형태 정리" src="https://github.com/user-attachments/assets/57fd7dba-d421-4b9f-9063-2f0a6227eb24" />

* **단일 버블 (`.flexible`)**
  * 버블 **가로/세로 크기가 콘텐츠에 따라 동적으로 변함**.
  * (짧은 메시지 → 작은 버블, 긴 메시지(최대 2줄) → 더 큰 버블)
* **회전 버블 (`.fixedSize(CGFloat)`)**
  * 버블 **가로/세로 크기 고정**
  * 본문 텍스트 영역의 높이도 고정
    * 텍스트가 1줄이든 2줄이든 상단(placeName) / 하단(date)과의 간격이 시각적으로 안정적으로 유지되도록 함.

#### 3) TO-BE
- 단일 버블(`.flexible`)
  - 버블 크기가 콘텐츠에 맞게 줄어들거나 커진다.
  * 폭은 maxWidth(기본 210)를 상한으로 두고, 내용이 짧으면 더 줄어들 수 있다.
  ```swift
  .frame(maxWidth: maxWidth, alignment: .leading)
  .fixedSize(horizontal: true, vertical: false)
  ```
  * fixedSize(horizontal: true)로 **짧은 텍스트일 때 폭이 불필요하게 늘어나지 않도록** 함.
- 회전 버블(`.fixedSize`)
  - 회전 UI에서 카드(버블) 사이즈가 매번 달라지면 흔들려 보임.
  * 따라서 버블 외곽 크기를 고정하고, 내부에서 텍스트 영역도 고정해서 안정감을 준다.
    1. **버블 전체 크기 고정**
       ```swift
       .frame(width: fixedSize, height: 98, alignment: .leading)
       ```
    2. **본문(content) 영역 높이 고정**
       ```swift
       content
       .frame(height: 36, alignment: .center)
       .clipped()
       ```
       - MessageBubble 내부에서 `.fixedSize`인 경우에만 본문 영역을 항상 동일한 높이(36으로 유지)
       - 텍스트가 1줄이면 영역 내부에서 여백이 생기고, 2줄이면 꽉차게 됨.
       - 1줄인 경우 텍스트는 세로의 중앙에 위치하게 된다.

<img width="300" alt="메시지버블 예시" src="https://github.com/user-attachments/assets/94d7c2ca-6bb2-40e7-9ce1-cfdf7266c5ff" />

https://github.com/user-attachments/assets/d1365673-ba9c-4a7b-88b7-f9e3f716c5df

---
### MaxHeightClamp 사용
#### 목적
- BubbleText(텍스트 영역 컴포넌트)는 `lineLimit(2)`로 줄 수는 제한하지만, 특정 상황(폰트 렌더링/라인 높이/레이아웃 제안)에 따라 예상보다 높이가 커질 수 있어서 **텍스트 영역의 최대 높이를 보조적으로 제한하기 위해** clampMaxHeight를 사용한다.
- 사용하지 않고 maxHeight로 조정할 경우 해당 인자로 넘겨준 값(CGFloat)으로 높이가 고정되어 버리는 현상 발생

#### 구조
1) **HeightKey: 실제 높이 전달용 PreferenceKey**
   ```swift
   struct HeightKey: PreferenceKey {
    static var defaultValue: CGFloat = 0
    static func reduce(value: inout CGFloat, nextValue: () -> CGFloat) {
        value = max(value, nextValue())
    }
   }
   ```
   - SwiftUI는 기본적으로 자식 뷰의 실제 크기를 부모가 직접 알기 어렵다.
   * PreferenceKey를 쓰면 **자식 → 부모 방향으로 값 전달**이 가능하다.
   * reduce에서 max를 쓰는 이유는 동일 key가 여러 번 올라올 때 가장 큰 값을 대표로 쓰기 위함.
   
2) **MaxHeightClamp: 측정값을 기반으로 높이를 clamp**
   ```swift
   struct MaxHeightClamp: ViewModifier {
    let maxHeight: CGFloat
    @State private var measured: CGFloat = 0
   
    func body(content: Content) -> some View {
        content
            .background(
                GeometryReader { proxy in
                    Color.clear
                        .preference(key: HeightKey.self, value: proxy.size.height)
                }
            )
            .onPreferenceChange(HeightKey.self) { height in
                let rounded = (height * 2).rounded() / 2
                if abs(rounded - measured) > 0.5 {
                    measured = rounded
                } else if measured == 0 {
                    measured = rounded
                }
            }
            .frame(height: min(measured == 0 ? maxHeight : measured, maxHeight))
    }
   }
   ```
   - 동작 순서:
     1. GeometryReader로 현재 콘텐츠가 차지한 실제 높이(proxy.size.height)를 측정
     2. 측정값을 HeightKey를 통해 Preference로 전달
     3. .onPreferenceChange로 높이 변화를 수신
     4. 높이가 아주 미세하게 흔들리는 경우(소수점 단위 변화)로 인한 무한 업데이트를 막기 위해 0.5 단위로 반올림
     5. 최종 height는
        * 측정 전(0): maxHeight를 사용
        * 측정 후: min(measured, maxHeight)로 clamp

3) **View 확장: clampMaxHeight 사용 편의**
   ```swift
   extension View {
    func clampMaxHeight(_ maxHeight: CGFloat) -> some View {
        modifier(MaxHeightClamp(maxHeight: maxHeight))
    }
   }
   ```
   - 어디서든 `.clampMaxHeight(50)` 형태로 재사용 가능하도록 확장 제공

#### 현재 상황에서 사용 방식
BubbleText에서 Text 뷰에 대한 모디파이어로 `.clampMaxHeight(50)`를 사용하여 **동적 높이를 보장**할 수 있도록 함.
---

### 2. MessageBubble 구성 요소 변경
#### 1) MessageBubble에 Message 자체를 넘기도록 수정
```swift
struct MessageBubble<Content: View>: View {
    let message: Message
    let layout: BubbleLayout
    let content: (Message) -> Content

    var maxWidth: CGFloat = 210

    init(
        message: Message,
        layout: BubbleLayout,
        @ViewBuilder content: @escaping (Message) -> Content = {
            BubbleText(
                text: $0.content
            )
        }
    ) {
        self.message = message
        self.layout = layout
        self.content = content
    }
	...
```
- 회전 버블의 경우 RotatingTextStack이 들어갈 것을 고려하여 **content는 유지**하되, 단일 버블에 대응하는 **기본값** 주입

#### 2) 구성 요소 변경
- 최신 여부 인디케이터 제거
- 장소 태그가 없을 경우에는 **주소로 표시**
- 우측 하단에 **메시지 작성 일시 텍스트 추가**
- 텍스트 영역과 하단 일시 텍스트 사이에 **Divider 추가**

---
### MessageBubble Divider 이슈 (SwiftUI)
#### 문제
- 배경
  - MessageBubble에 텍스트 영역과 하단 일시 텍스트 사이에 구분선을 넣고자 VStack 내부에 Divider()를 추가함.
- 발생한 문제
  - 지도 위에 렌더링되어 배치되는 버블 중 텍스트 영역이 한 줄 높이로 보여지는 버블의 경우 구분선이 사라졌다.

#### 시도했던 해결 (실패)
* `Divider()` → `Rectangle().frame(height: 1px)` 로 변경
  * → 동일 (여전히 레이아웃 요소라 공간을 요구함)
* `layoutPriority(1)` 적용
  * → 동일 (Divider가 사라지는 근본 원인이 ‘공간 부족’ + ‘최종 높이 확정 과정’이라 우선순위로 해결되지 않음)

#### 발견한 원인
Divider/Rectangle을 VStack 내부에 삽입하면 해당 뷰는 **레이아웃 계산 대상**이 된다.

텍스트가 짧은 메시지 버블이 렌더링될 경우 텍스트 영역이 최소 높이(한 줄)로 확정되고, VStack이 그 높이에 맞춰 수축하게 되면서 **Divider가 들어갈 추가 높이가 확보되지 않는 문제**가 생겼다.

#### 해결 방법
Divider를 레이아웃 계산에서 제외시키기 위하여 VStack 내부 요소가 아닌 **overlay**로 올리는 방식으로 변경하였다.

```swift
// 배치 방식
.overlay(alignment: .bottomLeading) {
	dividerOverlay
}

// 구현 방식
var dividerOverlay: some View {
	Rectangle()
		.fill(Color.black.opacity(0.8))
		.frame(height: 1 / UIScreen.main.scale)
		.padding(.horizontal, 12)
		.padding(.bottom, 29)
}
```

#### 결과
- 텍스트 줄 수에 관계없이 Divider가 안정적으로 노출됨.