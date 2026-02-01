> 작성자: 박하연  
> 관련 PR: https://github.com/boostcampwm2025/ios04-ChanaPing/pull/298, https://github.com/boostcampwm2025/ios04-ChanaPing/pull/303

## 경로 기록 기능: 한달 동안 머문 기록을 지도 위에 핀으로 표시하여 폴라로이드 사진처럼 보여주는 기능

### 1개만 있을 때 (기본 줌 레벨 16)
https://github.com/user-attachments/assets/d48071d1-4c2b-4853-8820-c79726e46b69

- 줌 레벨 17, 18은 너무 확대당해서 어딘지 못알아보겠어서 16으로 조정했습니다 ㅎㅎ

### 비교적 가까이 모여있을 때
<img width="482" height="794" alt="image" src="https://github.com/user-attachments/assets/784f37fc-f63b-4295-96cf-0f880b90a767" />

### 멀리 떨어져 있을 때
<img width="477" height="788" alt="image" src="https://github.com/user-attachments/assets/3c23d93e-9d71-4c6d-bb99-9367fc51042d" />

---

## PathRecordOverlayView 설계 (폴라로이드 카드 UI)

### 구조

- 전체 화면 dim (`Color.black.opacity(0.35)`)
- 중앙에 **카드 형태 컨테이너**
- 상단: MiniMap
- 하단: 연·월 타이틀 + 닫기 버튼

---

## MiniMap 전용 MapView 분리 및 SwiftUI Wrapper 구성

### 설계 의도

- 기존 MapView와 **완전히 독립**
- PathRecord 전용 책임 (읽기 전용, 인터랙션 최소화)

### 구성

- `MiniMapViewController` (UIKit)
- `MiniMapWrapper` (`UIViewControllerRepresentable`)
- `PathRecordMiniMapView` (SwiftUI View)

### 흐름

```
PathRecordOverlayView
 └─ PathRecordMiniMapView
     └─ MiniMapWrapper
         └─ MiniMapViewController

```

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant PRV as PathRecordOverlayView (SwiftUI)
    participant PMMV as PathRecordMiniMapView (SwiftUI)
    participant W as MiniMapWrapper (UIViewControllerRepresentable)
    participant VC as MiniMapViewController (UIKit)
    participant MV as NMFMapView (Naver Maps SDK)

    User->>PRV: "흔적 따라가기" 버튼 탭(섹션 헤더)
    PRV->>PRV: isPresented = true (overlay 표시)
    PRV->>PMMV: messages 전달 (PathRecord 데이터)

    PMMV->>W: MiniMapWrapper(messages)
    W->>VC: makeUIViewController() (초기 생성 시)
    VC->>MV: viewDidLoad() NMFMapView 생성/세팅

    Note over W,VC: SwiftUI 상태 변경 시 반복 호출
    W->>VC: updateUIViewController() render(messages)

    VC->>VC: pendingMessages 저장
    VC->>VC: viewDidLayoutSubviews() 또는 renderIfPossible()
    VC->>VC: bounds 체크 (width/height > 0)

    VC->>VC: 메시지 정렬/좌표 변환 [Message] -> [Coordinate] -> [NMGLatLng]
    VC->>MV: 기존 오버레이 제거 (marker.mapView=nil, path.mapView=nil)

    VC->>MV: 마커 추가 NMFMarker.position 지정 -> mapView 지정
    alt positions.count >= 2
        VC->>MV: 경로선 추가 NMFPath.path 지정 -> mapView 지정
    end

    VC->>VC: 카메라 정책 적용 (zoom 제한/fit 전략 선택)
    VC->>MV: moveCamera(update) - single: scrollTo+zoomTo - multi: fit(bounds,padding)

    MV-->>User: MiniMap 렌더링 완료 (마커/경로선/줌 반영)

```

---

## 메시지 좌표 기반 마커 + 경로선(Path) 렌더링

### 처리 흐름

1. 메시지 시간순 정렬
2. 좌표 → `NMGLatLng` 변환
3. 마커 생성 (day label 포함)
4. 2개 이상일 경우 경로선 추가

### 마커

```swift
let marker = NMFMarker(position: position)
marker.iconImage=MarkerAssets.pin
marker.captionText= dayLabels[index]
marker.mapView= miniMapView
```

### 경로선

```swift
let polyline = NMFPolylineOverlay(positions)
polyline.pattern= [6,3]
polyline.mapView= miniMapView
```

---

## 카메라 이동 & bounds-fit 처리

### 케이스 분기

- **메시지 1개** → 해당 좌표로 scroll + max zoom
- **여러 개** → 전체 좌표를 감싸는 bounds 계산 후 `fit`

```swift
let update=NMFCameraUpdate(fit: bounds, padding:40)
miniMapView.moveCamera(update)
```

### 주의 포인트

- view / mapView bounds가 0일 때 이동하면 실패
- `viewDidLayoutSubviews` 이후 1회만 적용 (`didApplyOnce`)

---

## SF Symbols(mappin) 마커 이미지 캐싱

### 목표

- 매번 이미지 생성 ❌
- 앱 생애주기 동안 **한 번만 생성 후 재사용**

### 구현

```swift
enum MarkerAssets {
    static let mappin: NMFOverlayImage = {
        let config = UIImage.SymbolConfiguration(pointSize: 14, weight: .regular)

        let uiImage = UIImage(systemName: "mappin", withConfiguration: config)?
            .withTintColor(.systemRed, renderingMode: .alwaysOriginal)

        return NMFOverlayImage(image: uiImage ?? UIImage.checkmark)
    }()
}
```