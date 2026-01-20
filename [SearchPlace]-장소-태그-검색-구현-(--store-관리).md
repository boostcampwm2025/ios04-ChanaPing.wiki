## 1. 장소 태그 검색 모달(오버레이)로 구현 (PlaceSearchOverlayView)
### 배경
- 메시지 작성 화면에서의 입력 흐름을 깨지 않도록 하기 위하여 장소 태그는 **현재 화면 위에서 빠르게 검색/선택**할 수 있도록 하고자 함.
  - Navigation push가 아닌 **오버레이(모달) 형태**로 띄워 사용자가 현재 입력 컨텍스트를 유지한 채로 태그만 선택하도록 설계.

### UI 구성
- 전체 화면을 ZStack으로 덮고 뒷배경을 Color.black.opacity(0.35)로 dim 처리
- dim 영역 탭 시 즉시 dismiss (`store.send(.dismiss)`)
- 키보드 포커스 UX:
  - 오버레이 등장 시 `isFocused = true`로 검색창 자동 포커스
  - 카드 내부 탭 시 키보드 내리도록 처리 (`isFocused = false`)

### 화면 상태 표현(Phase 기반)
* **idle** : “검색어를 입력해 주세요.”
* **loading** : ProgressView()
* **empty** : “검색 결과가 없어요.”
* **failed(message)** : 에러 메시지
* **loaded** : 결과 리스트 표시

## 2. 장소 태그 선택 완료 시 작성 화면 필드에 반영
- 사용자가 작성 화면 하단의 장소 필드를 탭 -> PlaceSearchOverlay를 `isPlaceSearchPresented = true`로 표시
- 오버레이에서 결과 탭 -> PlaceSearchStore가 `onSelect(place)` 콜백 호출
- 작성 화면(Store)에서 `.searchPlace(selected.name)` Intent 처리
  - placeText 업데이트
  - 오버레이 닫기

## 3. 사용자 위치 기준 장소 검색 기능 구현 (반경 필터)
### 요구사항
- 작성 화면 진입 시 사용자 현재 위치를 이미 가지고 있는 상태로 가정함.
- 검색 결과는 전국 기준이 아닌, **사용자 위치 기준 반경 60m 이내**만 노출해야 함.

### 구현
- `placeRepository.searchPlace(query:)`로 장소 후보 리스트를 받아온 뒤, mapx/mapy를 좌표로 변환하여 Place로 매핑
  <img width="902" height="672" alt="스크린샷 2026-01-14 오후 4 30 36" src="https://github.com/user-attachments/assets/084f30e2-a2ba-4ebd-9638-c3fafdadc0d7" />
  ![](%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202026-01-14%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%204.30.36.png)
  - 네이버 Local Search API 호출 응답 결과값을 보면, **mapx/mapy**로 넘겨준다.
  - 이때 **mapx/mapy**는 **WGS84(위/경도)**이지만 `*10^7` **스케일된 정수값**이다.
  - 따라서 Coordinate 타입으로 클라이언트에서 사용하기 위해서는 `latitude = mapy / 10_000_000`, `longitude = mapx / 10_000_000`로 변환하여 저장하여야 한다.
- `userLocation.distance(to:) <= radiusMeters`로 반경 필터링하고, 사용자와 가까운 순으로 정렬

### 거리 계산 유틸: Coordinate.distance(to:)
- Haversine 기반으로 미터 단위 거리 계산

## 4. PlaceSearchOverlayView에 MVI 적용: PlaceSearchStore

### 4-1) 초기 구현
#### 고려 사항
- 사용자가 한 글자씩 입력할 때 자동적으로 검색되는 동작을 위해, 입력 이벤트 기반 검색 트리거 + 디바운스 + 취소가 가능한 구조 필요

#### State/Phase
* query: 현재 입력값
* results: 검색 결과
* phase: `.idle` / `.loading` / `.loaded` / `.empty` / `.failed(String)`

#### 자동 검색 (타이핑 기반)
1. queryChanged 발생 시 setQuery로 state 업데이트
2. scheduleSearch(for:) 호출
3. scheduleSearch에서
   - 이전 검색 Task 취소
   - 300ms 디바운스 후 performSearch 수행
4. submit은 `immediate = true`로 **디바운스 없이 즉시 검색**

#### 검색 실행
1. performSearch에서 phase를 `.loading`으로 설정하고 results 초기화
2. `searchNearbyPlaces.execute(query:userLocation:radiusMeters:)` 호출
   - 결과에 따라 `.loaded` 또는 `.empty`
   * 실패 시 `.failed("검색 중 오류...")`

#### View - Store 연결
* dim 탭 → `.dismiss`
* TextField 입력 → `.queryChanged`
* submit → `.submit`
* 결과 탭 → `.tapResult(place)` → `onSelect(place)` 콜백

### 4-2) 초기 구현 기반 리팩터링
#### 목표
- 검색 중 취소(cancelled)와 실제 실패 구분 용이
- debounce/cancel 로직과 UI 상태 변경 결합 약화
- 검색 로직 단위 테스트 용이

-> 검색 작업을 **결과를 반환하는 Task로 분리**하는 방향으로 리팩터링 진행

#### 리팩터링 a) 검색 Task를 반환형 구조로 변경
```swift
private var searchTask: Task<[Place], Never>?
```
* 기존 반환형 Void -> 검색 작업이 [Place]를 직접 반환하도록 변경 
* 결과 처리 시점이 명확해져 테스트 및 디버깅이 쉬워짐

#### 리팩터링 b) debounce + cancel 흐름 정리
```swift
searchTask?.cancel()
searchTask = nil
```
* 새로운 검색 요청이 들어오면 기존 Task 즉시 취소
* 300ms debounce 이후 실제 검색 실행
* 취소된 검색(URLError.cancelled)은 정상 흐름으로 간주

#### 리팩터링 c) 검색 단계별 상태 전이 정리
* 검색 시작 시: .loading
* 결과 없음: .empty
* 결과 있음: .loaded([Place])
* 네트워크 실패 시: .failed(String)

-> Phase.loaded가 결과를 직접 보유하도록 변경하여 UI에서 state.phase.results 형태로 단순 접근 가능하게 개선

#### 리팩터링 d) state 변경을 MainActor에서만 수행하도록 정리
`Store.send(intent:)`는 **사용자 입력(Intent) -> Action -> Reduce**로 흘러가는 **동기적인 상태 전이**에 사용된다.
그러나 현재 PlaceSearchStore는 debounce, 네트워크 요청, Task cancel, Task 완료 시점 정리 등 **Intent 외부에서 발생하는 비동기 이벤트**가 존재하므로 `send(intent:)`를 다시 호출하는 것은 **의미적으로 부정확**하다. (Intent가 사용자 의도인지, 시스템 이벤트인지의 개념이 흐려짐)

그렇다고 초기 구현과 같이 직접 State에 접근하여 값을 변경하는 순간 **상태 변경 규칙이 코드 전체에 흩어지게 되므로** 이는 좋지 못한 상태 관리 방식이다.

따라서 `apply(_:)` 함수를 해당 Store 내에 헬퍼 함수로 추가하여 사용하는 방식을 채택하였다.
```swift
@MainActor
private func apply(_ action: Action)
```
* Store 외부 진입 경로(send)와 내부 비동기 흐름 분리 목적
  * apply는 **내부 시스템 이벤트 전용 상태 반영 경로**로 활용됨.
* 비동기 Task 내부에서도 state 변경은 항상 MainActor에서 수행 (동시성 안정성 보장 명시)
* reduce 호출 중복을 줄이기 위한 Store 내부 헬퍼로 사용
  * Store 프로토콜에는 영향 없음 (해당 Store 전용)

#### 효과
* 검색 로직과 UI 상태 반영 책임 분리
* debounce / cancel / error 흐름이 명확해짐
* 검색 결과가 완료 시점에 한 번만 state에 반영되어 UI 깜빡임 감소