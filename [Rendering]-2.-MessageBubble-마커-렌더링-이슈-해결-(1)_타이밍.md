## 마커 렌더링 이슈 해결 과정 (1)


#### 1) 렌더 타이밍 이슈 발생
위와 같이 수정한 MessageBubble을 그대로 이미지로 렌더링(BubbleImageRenderer)했을 때 다음과 같은 렌더링 타이밍 이슈가 생김.

- **한 줄짜리 단일 버블이 두 줄 높이로 계산되는 현상**
- 텍스트 높이를 clamp로 제한해도, **렌더 시점에서 clamp가 반영되기 전에** 이미지가 만들어짐.
- 결과적으로 동적 높이 조절이 적용되지 않는 것처럼 보임.

#### 2) BubbleImageRenderer를 비동기 렌더링으로 수정
- **변경 내용**
  - BubbleImageRenderer의 렌더 함수들을 async로 변경하고, 내부에서 **한 번 yield**하여 레이아웃 세팅을 기다리도록 수정
  ```swift
  private func render<V: View>(view: V, scale: CGFloat) async -> UIImage {
    	await Task.yield()
    	let renderer = ImageRenderer(content: view)
    	renderer.scale = scale
    	renderer.isOpaque = false
    	return renderer.uiImage ?? UIImage()
  }
  ```
- **의도**
  - SwiftUI 내부 레이아웃 계산이 끝난 후에 다음 프레임에서 렌더가 진행되도록 유도
  - clamp/lineLimit 등 뷰 레이아웃 결과가 이미지에 안정적으로 반영되게 함.

#### 3) 비동기 렌더 적용을 위한 호출부 변경
렌더 함수들이 async로 수정되면서 마커 이미지가 준비되기 전에 지연이 생기게 됨.
따라서 실제 버블 이미지가 준비될 때까지 **임시 표시 전략이 필요**해짐.

- MessageMarkerManager에서 렌더링을 Task로 감싸 적용
- 렌더 완료 전에는 기본 마커로 표시

#### 4) 네이버 기본 마커 깜빡임 발생 -> placeholder + fade-in으로 깜빡임 완화
- **현상**
  - 비동기 렌더 도입 후 실제 버블 이미지가 적용되기 전 잠깐동안 **네이버 기본 마커 핀이 한 번 보였다가 사라지는 깜빡임** 발생.
- **해결**
  - 마커 생성 시 기본 핀을 노출하지 않도록 최초 마커 생성 시 iconImage에 **투명 placeholder (1px)**를 먼저 삽입.
  - 실제 버블 이미지 적용 시 **fade-in 애니메이션 적용**
  ```swift
  marker.iconImage = MarkerPlaceholder.overlayImage
  marker.alpha = 0.0
  ```
  - 렌더 후 적용 시
    - 첫 적용: fade-in
    - 이후 갱신: alpha 유지 + icon만 교체

#### 5) 같은 key에 대해 updateMarker가 두 번씩 호출되는 문제 발생
- **현상**
  - 이 시점부터 마커 이미지가 렌더된 후에 두 번 깜빡이는 것으로 보임.
- **확인**
  - 로그를 찍어보니 동일 Key에 대해 updateMarker()가 연속으로 호출되고 있었고, 원인은 MessageMarkerManager가 아닌 상위 호출 루트였음.
  - 호출 루트: `SwiftUI -> UIViewControllerRepresentable.updateUIViewController -> MapViewController.loadMessages -> MessageMarkerManager.loadMessages -> rebuildAllMarkers -> updateMarkersForCoordinate -> updateMarker`
  - 즉, **updateUIViewController가 자주 호출되는 SwiftUI 특성** 때문에 **messages가 변하지 않아도 loadMessages가 반복**되며 전제 리빌드가 발생했던 것으로 확인됨.

#### 6) updateUIViewController에서 messages 변경 시에만 loadMessages를 호출하도록 차단
```swift
func updateUIViewController(_ uiViewController: MapViewController, context: Context) {
	let snap = messagesSnapshot(messages)

	// 동일 메시지인 경우 loadMessages() 호출 X
	guard context.coordinator.lastMessagesSnapshot != snap else { return }

	context.coordinator.lastMessagesSnapshot = snap
	uiViewController.loadMessages(messages)
}
```
- Representable의 Coordinator에 **마지막 메시지 스냅샷을 저장**
  - 스냅샷 기준: 메시지의 id로 hash 생성 (렌더/좌표 그룹핑은 내부에서 처리)
- updateUIViewController에서 **동일하다고 판단될 시 리빌드(loadMessages) 호출을 막음**.

#### 요약
- **BubbleImageRenderer (async 렌더)**
  - renderSingleBubble, renderRotatingBubble, renderStackBubble → 모두 async
  * 내부 render에서 Task.yield()로 레이아웃 세팅 타이밍 보정
- **MessageMarkerManager (placeholder + fade + task 누적 방지)**
  - 마커 생성 시 placeholder icon + alpha 0
  - 렌더링은 Task로 수행하고, 같은 key 렌더 Task는 calcel하여 누적 방지
  - 첫 렌더만 fade-in, 이후는 alpha 유지
- **MapViewWrapper (Representable 중복 호출 차단)**
  - updateUIViewController에서 messages snapshot 비교
  - 동일 messages인 경우에는 loadMessages를 호출하지 않음 -> 중복 렌더/깜빡임 제거