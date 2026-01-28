### 1. 네이버 장소 검색 페이지네이션 구현
#### 1) Repository/UseCase 계층: start 기반 재호출 구조
* `NaverPlaceSearchRepositoryImpl.searchPlace(query:start:)`는 start를 받아 네이버 장소 검색을 재호출
* `SearchNearbyPlaceUseCase.execute(query:userLocation:start:)`는 DTO → Place 변환 후 사용자 위치 기준 정렬 수행

> **Store**: **‘start를 얼마로 요청할지’** 관리,
> **정렬/가공 로직**은 **UseCase**에서 일관되게 처리

#### 2) Store: 페이지네이션 상태 및 액션 추가
- **Intent 추가**
  * `.scrollReachedBottom`
    * 뷰에서 마지막 셀이 나타날 때 트리거되어 loadMore() 호출
- **Action 추가**
  * `.appendResults([Place])`: 기존 결과 뒤에 이어붙이기
  * `.setPagination(nextStart:hasMore:)`: 다음 요청 start 갱신 + 추가 로드 가능 여부 갱신
  * `.setLoadingMore(Bool)`: 중복 호출 방지 플래그
- **State 추가**
  * display: Int = 5 : 페이지당 수(기본값 및 최댓값 = 5)
  * nextStart: Int = 1 : 다음 start
  * hasMore: Bool = true : 더 불러올 수 있는지
  * isLoadingMore: Bool = false : 로딩 중 중복 호출 방지

#### 3) 검색 로직: 새 검색 시 페이지 상태 초기화
* `search(for:)` 실행 시:
  * 기존 searchTask, loadMoreTask 취소
  * `nextStart = 1`, `hasMore = true`, `isLoadingMore = false`로 초기화
  * 첫 페이지 요청은 start: 1로 수행
* 첫 페이지 결과 반영 후:
  * `hasMore = (results.count == display)`
  * `nextStart = 1 + results.count`

#### 4) loadMore 로직: 상태 기반 방어 + defer로 로딩 플래그 정리
* loadMore()는 아래 조건에서만 동작:
  * 현재 phase == .loaded
  * hasMore == true
  * isLoadingMore == false
  * query 비어있지 않음
  * userLocation 존재
* 실행 흐름:
  1. cancelLoadMore()
  2. setLoadingMore(true)
  3. start = state.nextStart로 요청
  4. 결과가 있으면 .appendResults
  5. nextStart / hasMore 갱신
  6. defer로 setLoadingMore(false) 보장

#### 5) View: 마지막 셀 노출 시 바닥 도달 트리거
* `.loaded(let results)`에서 ForEach 항목 중 **마지막 place가 onAppear 될 때** `store.send(.scrollReachedBottom)` 호출
* Store는 isLoadingMore로 중복 호출을 방어

### 2. 부분 단어 검색 확인
- 현재 쿼리가 바뀔 때마다 API 요청을 보내는 구조로 구현되어 있음.
  - queryChanged에서 `search(for:)` 바로 호출
- 그러나 **네이버 Local Search API 자체가 부분검색 지원을 잘 해주지 않음.**
  - 네이버 지역검색은 일반적인 like 검색이 아닌, **연관 검색(형태소/토큰 기반)**으로 동작함.
    - “판” -> 결과가 잘 나오지 않음.
    - “판교” -> 결과가 잘 나옴.
