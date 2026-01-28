### 1. 마커 렌더링 최종 이슈 분석
초기 상황: 지도 드래그/줌 제스처마다 전체 버블 깜빡임 발생

#### 1) 문제
- 앞 단계(비동기 렌더 + placeholder + fade + Representable 스냅샷 가드)를 적용한 뒤에도 **지도 드래그 / 줌 인아웃 제스처**를 할 때마다 화면에 보이는 버블들이 **전부 다시 깜빡이는 현상**이 남아있었음.

#### 2) 원인
- 기존 loadMessages() 흐름이 **매번 전체 마커를 삭제 후에 재생성하는 구조(clearAll -> rebuild)**로 되어있었음.
- 지도 상태 변화(줌/드래그 등)로 인해 update가 들어올 때도 **전체 리렌더링 + 전체 페이드**가 반복되었음.
  - 마커가 다시 생성되거나, 아이콘이 다시 렌더링되거나, 페이드가 다시 적용되는 모습을 보임.

### 2. 해결: 메시지 스냅샷 diff 기반 업데이트 + 렌더 시그니처로 재렌더 차단

#### a) 목표
- 바뀐 좌표만 업데이트
- 아이콘 상태가 같으면 렌더 스킵

#### b) AS-IS
기존 MessageMarkerManager는 메시지 갱신 시 좌표 단위가 아닌 전체 업데이트가 발생하여 **불필요한 마커 갱신/아이콘 재렌더링**이 반복됨.

- 동일 좌표 내 메시지 변경이 없음에도 updateMarker가 호출됨.
- 동일한 아이콘 상태임에도 이미지 재렌더가 발생
- 성능(렌더 비용) + 상태 정합성(깜빡임) 측면에서 개선 필요

#### c) 변경 사항
1. **applySnapshot()에 diff 로직 도입 (좌표 단위 최소 업데이트)**
   - 기존 place / noPlace 좌표 집합과 신규 스냅샷을 비교
   - `added / removed / changed` 좌표만을 선별
     - added: 새로 생긴 좌표
     - removed: 사라진 좌표
     - changed: 기존 좌표 중 **메시지 id 집합이 바뀐 좌표**
   - changed 판단 기준은 **메시지 id 집합 변경 여부**
     ```swift
     oldIDs != newIDs -> changed coordinate
     ```
     - offset 좌표가 유지되면 -> Coordinate 자체도 동일
     - 메시지 id 구성도 동일하면 -> changed로 잡히지 않음.
     - -> updateMarker를 필요한 상황에만 부르게 됨.
   - -> 이를 통해 실제로 변경된 좌표에 대해서만 updateMarkersForCoordinate를 호출하도록 개선.
2. **MarkerRenderSignature 기반 아이콘 재렌더 스킵**
   - MarkerRenderSignature 구성
     - marker kind (single / rotating / stack)
     * 첫 메시지 id
     * 표시 메시지 개수
     * 메시지 id hash
       ```swift
       if lastRenderedSignature[key] == signature {
       return // 아이콘 재렌더 스킵
       }
       ```
   - -> 메시지 구성은 같고 좌표 diff만 발생한 경우의 렌더링 비용 제거.
   - placeholder + face와 결합되어 발생하던 불필요한 깜빡임 감소.
3. **렌더/페이드 Task 누적 방지 + 애니메이션 상태 정합성 유지**
   - renderTasks[key], fadeTasks[key]를 key 단위로 관리
   - 새 렌더 시작 전 기존 Task 취소 -> **최신 상태만 반영**
   - syncAnimationStateIfNeeded()로 rotating/stack 타입의 상태가 없으면 생성, single이면 제거
   - -> 결과적으로 빠르게 연속 호출되어도 이전 렌더가 뒤늦게 덮어쓰는 현상을 방지하고, 애니메이션 상태와 렌더 상태가 엇갈리는 문제가 줄어듬.

---
## MessageMarkerManager 동작 방식
### 요약
> 1. 메시지 배열을 좌표별로 그룹화
> 2. diff로 바뀐 좌표를 골라서 필요한 마커만 생성/업데이트
> 3. 아이콘은 상태가 바뀐 경우에만 비동기로 렌더
> 4. 회전/스택 버블은 프레임마다 교체

### 1. 입력(messages)이 들어오면 loadMessages()
- loadMessages()는 내부에서 applySnapshot()을 호출
* 여기서 메시지를 두 개의 저장소로 분리하여 구성

#### 저장소 구조
* **placeTag 있는 메시지들: 원본 좌표 그대로**
  * `placeMessagesByCoord[Coordinate] = [Message]`
* **placeTag 없는 메시지들: place 좌표와 겹치면 offset 좌표로 분산**
  * `noPlaceMessagesByCoord[Coordinate] = [Message]`

### 2. applySnapshot() 동작
1. 기존 좌표 집합(oldTotalCoordinates)과 새 좌표 집합(newTotalCoordinates) 비교
2. removed / added / changed 좌표를 계산
3. removed 좌표는 마커 제거
4. added/changed 좌표만 updateMarkersForCoordinate() 호출

-> 전체를 재생성하지 않고 바뀐 좌표에 대해서만 작용하도록 함.

### 3. 좌표 하나 업데이트: updateMarkersForCoordinate(coord)
좌표 하나에 대해 마커가 최대 2개 생길 수 있음:
* Place 마커 (isPlace: true)
* NoPlace 마커 (isPlace: false)

각 케이스에 대해
* 해당 좌표에 메시지가 있거나(또는 기존 마커가 남아있으면) updateMarker() 실행
* 메시지도 없고 마커도 없으면 스킵

### 4. 실제 마커 업데이트: updateMarker(coord, isPlace)
1. **key 생성**: `MarkerGroupKey(coordinate:isPlace:)`
2. **마커가 있으면 재사용, 없으면 생성** (makeMarker()로 placeholder + alpha 0)
3. 해당 좌표 메시지 중 최신 displayLimit개만 추림
4. `MarkerType.from(messages:)`로 타입 결정
   * single / rotating / stack
   * 메시지 없으면 마커 제거 후 종료
5. **애니메이션 상태(sync) 맞춤** (rotating/stack이면 상태 생성)
6. 터치 핸들러 등록(탭 시점의 최신 메시지를 다시 읽어서 전달)
7. **MarkerRenderSignature 생성**
   * 이전 시그니처와 같으면 **렌더 스킵**
8. **렌더 필요 시 scheduleInitialRender() 실행**
   * key 단위로 기존 render task cancel
   * 비동기 렌더 완료 후 **현재 마커가 여전히 같은 객체인지 검증** 후 적용
   * 첫 적용만 fade-in, 이후는 alpha 유지 + icon만 교체

### 5. 회전/스택 애니메이션: updateAnimations()
* 타이머(60fps)에서 매 프레임 호출됨
* animationStates의 key들을 순회
  * rotation interval이 지났으면 애니메이션 시작
  * 진행 중이면 progress 업데이트
  * 매 프레임 이미지를 다시 렌더하여 marker.iconImage 교체
* 이때도 render task는 cancel 후 최신만 반영

### 동작 흐름
```mermaid
flowchart TD
  A[MapViewWrapper] --> B[MapViewController 생성]
  A --> C{messagesSnapshot 변경됨?}
  C -->|아니오| X[return]
  C -->|예| D[loadMessages 호출]

  B --> D
  D --> E[MessageMarkerManager.loadMessages]
  E --> F[applySnapshot 실행]

  %% snapshot build
  F --> G[새 메시지 스토어 구성]
  G --> H[이전 좌표 집합 계산]
  G --> I[신규 좌표 집합 계산]

  %% diff
  H --> J[diff 계산]
  I --> J
  J --> K[changed 좌표 선별]

  %% store swap
  K --> L[스토어 교체]

  %% removed
  L --> M[removed 좌표 마커 제거]

  %% added + changed
  L --> N[added + changed 좌표만 업데이트]
  N --> O[updateMarkersForCoordinate]

  %% per coordinate
  O --> P{Place 메시지 있음 또는 기존 마커 있음}
  P -->|예| R1[updateMarker place]
  P -->|아니오| Q1[skip]

  O --> S{NoPlace 메시지 있음 또는 기존 마커 있음}
  S -->|예| R2[updateMarker noPlace]
  S -->|아니오| Q2[skip]

  %% updateMarker internals
  subgraph UM[updateMarker]
    U1[MarkerGroupKey 생성]
    U2{마커 존재?}
    U3[기존 마커 재사용]
    U4[마커 생성 placeholder]
    U5[표시 메시지 계산]
    U6{MarkerType 결정}
    U7[마커 제거]
    U8[애니메이션 상태 동기화]
    U9[touchHandler 등록]
    U10[RenderSignature 생성]
    U11{Signature 동일?}
    U12[렌더 스킵]
    U13[렌더 예약]

    U1 --> U2
    U2 -->|예| U3
    U2 -->|아니오| U4
    U3 --> U5
    U4 --> U5
    U5 --> U6
    U6 -->|없음| U7
    U6 -->|있음| U8
    U8 --> U9
    U9 --> U10
    U10 --> U11
    U11 -->|예| U12
    U11 -->|아니오| U13
  end

  R1 --> UM
  R2 --> UM

  %% render
  subgraph IR[초기 렌더링]
    I1[기존 렌더 Task 취소]
    I2[비동기 이미지 렌더]
    I3{취소 또는 마커 변경됨?}
    I4[아이콘 교체]
    I5[페이드 인 적용]

    I1 --> I2
    I2 --> I3
    I3 -->|문제 없음| I4
    I4 --> I5
  end

  U13 --> IR

  %% animation loop
  T[60fps 타이머] --> U[updateAnimations]
  U --> V[animationStates 순회]
  V --> W{애니메이션 대상?}
  W -->|아니오| V
  W -->|예| Y{애니메이션 중?}
  Y -->|아니오| Z[시작 여부 판단]
  Y -->|예| AA[progress 계산]
  AA --> AB[회전 버블 렌더]

```
