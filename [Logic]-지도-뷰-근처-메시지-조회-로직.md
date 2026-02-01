> 작성자: 박하연  
> 관련 PR: https://github.com/boostcampwm2025/ios04-ChanaPing/pull/293

### Naver Map 카메라 뷰포트(BoundingBox) 계산
#### 배경
- UseCase에 BoundingBox 로직을 작성하다가, MapSDK에서 기능을 제공할 것 같다는 생각이 들었음
- 확인 결과 SDK에서 뷰포트 영역을 제공하고 있었기 때문에 해당 값을 활용하는 것으로 방향을 변경 [SDK문서 참고](https://navermaps.github.io/ios-map-sdk/guide-ko/2-2.html)

#### 구현
- NMFMapView 는 현재 화면에 보이는 영역을 `NMGLatLngBounds` (MBR) 형태로 제공
- 이 값을 그대로 Domain 레벨의 BoundingBox 로 변환하면 “현재 사용자에게 실제로 보이는 지도 범위” 기준의 Nearby 조회 가능

```swift
let nmfBounds = mapView.contentBounds
let domainBounds = BoundingBox(
    minLatitude: nmfBounds.southWestLat,
    maxLatitude: nmfBounds.northEastLat,
    minLongitude: nmfBounds.southWestLng,
    maxLongitude: nmfBounds.northEastLng
)
```

### 카메라 이동 이벤트 기준 Nearby 조회 트리거 정리
#### 사용한 카메라 이벤트
- mapViewCameraIdle
  - 사용자가 드래그/줌을 끝낸 시점
  - Nearby 메시지 조회의 메인 트리거
- cameraDidChangeByReason == NMFMapChangedByLocation
  - 위치 추적 모드(direction / compass)에서의 자동 이동
  - Idle 이벤트가 발생하지 않는 경우를 보완

#### 적용 코드
```swift
func mapViewCameraIdle(_ mapView: NMFMapView) {
    onCameraIdle?(coordinate, **domainBounds**)
}

func mapView(_ mapView: NMFMapView, cameraDidChangeByReason reason: Int, animated: Bool) {
    guard reason == NMFMapChangedByLocation else { return }
    guard positionMode == .direction || positionMode == .compass else { return }

    onCameraChangedByLocation?(coordinate, **domainBounds**)
}
```

→ “카메라 상태 변화 → viewport 계산 → Store 전달” 이 일관되게 유지됨

### SwiftUI onAppear 의존 제거 & viewport 단일 소스화

#### 기존 문제
- `MapView.onAppear` 시점에는 UIKit 기반 NMFMapView 레이아웃이 아직 완료되지 않았을 수 있음
- 따라서 BoundingBox를 신뢰할 수 없음 (!!)

#### 해결
- 초기 Nearby 조회도 MapViewController에서만 발생
- SwiftUI onAppear 에서는 `카메라 좌표 설정`, `네트워크 상태 체크만 수행`
- 실제 데이터 조회는 항상 `cameraIdle` / `cameraChangedByLocation` 이벤트 기반

→ “초기 진입 / 이후 이동” 모두 동일한 흐름으로 처리