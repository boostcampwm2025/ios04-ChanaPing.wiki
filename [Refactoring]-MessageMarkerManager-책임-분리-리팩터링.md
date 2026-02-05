
### 1. 테스트 타겟 정의
이번 테스트 목적: 리팩터링 전/후 동작이 동일함을 테스트로 보장하고자 함.
따라서 다음과 같은 요소가 필요했음.
1. 외부 의존 제거 (NMapsMap, UIImage 렌더링, Task 등): 각 프로토콜 + 어댑터
2. 동작이 같음을 확인하기 위한 관찰 가능한 증거 확보: Spy로 카운트/호출 기록
   - 분기 고정: Stub으로 항상 특정 결과 값 반환

### 테스트로 고정할 행동 목록 정의

#### A. 스냅샷/그룹핑 규칙
* placeTag 있는 메시지는 `newPlace[placeTag.coordinate]`로 들어간다.
* placeTag 없는 메시지는 기본 `message.coordinate`로 들어가되, 같은 좌표에 place가 있으면 `coordinate.offset(for: message.id)`로 들어간다.
* 메시지는 createdAt 오름차순으로 정렬 후 append 된다.
* 실제 표시 대상은 suffix(displayLimit)만 사용된다.

#### B. diff 규칙
* oldKeys/newKeys로 removed/added/common을 계산한다.
* common 중 idsHashForKey가 다르면 changed로 처리한다.
* removed는 마커 제거(attach/detach/task cancel/상태 정리 포함)
* added + changed만 updateMarkersForKey 호출

#### C. 렌더 스킵 규칙
* MarkerRenderSignature(kind, firstMessageId, count, idsHash) 동일하면 렌더 스킵
* rotating/stack + 이미 애니메이션 돌고 있고 + hasFadedIn이면 초기 렌더로 덮어쓰지 않는다.

#### D. 클러스터 모드 전환 규칙
* zoomLevel <= 16 이면 cluster ON
* ON: 개별 마커 detach + clusterer attach + cluster item sync
* OFF: clusterer detach + 개별 마커 attach 복구
* cluster 모드면 updateAnimations()는 아무것도 하지 않는다.

### 2. MessageMarkerManager 네이버맵 의존성 제거
### 목표
지도 마커/클러스터 기능을 유지하면서 MessageMarkerManager가 Naver Maps SDK (NMapsMap) 타입을 직접 알지 않도록 분리
**-> 도메인 로직(마커 상태/diff/애니메이션)은 유지, 지도 SDK 종속 구현은 어댑터 계층으로 이동**

### AS-IS
- MessageMarkerManager가 **NMapsMap에 직접 결합**되어 있었다.
  * 마커 생성에 NMFMarker, NMGLatLng 등 SDK 타입이 그대로 노출됨.
  * 클러스터링에 NMCClusterer 및 업데이트 로직이 매니저 내부에 섞여 있음.
  * ViewController/SwiftUI 레이어에서 매니저 생성 시 SDK 타입 초기화가 필요해짐.
  * 테스트가 어려움 (NMapsMap 타입 없이 매니저 단위 테스트 불가).

### TO-BE
- MessageMarkerManager는 추상화된 포트(Protocol)만 의존함.
  - Naver SDK 의존은 다음 구현체로 완전히 격리됨
    * NaverMarkerFactory (MarkerFactoryProtocol 구현)
    * NaverMapViewAdapter (MapViewProtocol 구현)
    * NaverClustererAdapter + NaverClustererFactory (ClustererProtocol 구현)
    * LeafMarkerUpdater, ClusterMarkerUpdater (SDK 전용 업데이트 로직)
- SDK 교체 시 매니저는 그대로, 위의 구현체들만 갈아끼우면 되도록 하였다.

#### (A) Domain/MapProtocol
지도/마커/클러스터를 Protocol로 분리
- MapViewProtocol
  * 역할: 지도 뷰 존재를 나타내는 **핸들**
  * MessageMarkerManager는 지도 SDK 세부 타입을 몰라도 됨.
  * 실제 구현은 NaverMapViewAdapter(NMFMapView)가 함.
- MarkerProtocol
  - 역할: 마커 조작 기능 최소 제공
    * alpha 바꾸기
    * 아이콘 이미지 바꾸기 (setIcon)
    * 지도에 붙였다/떼기 (setAttached)
    * 탭 핸들러 달기 (setOnTap)
  * MarkerManager에서의 NMFMarker 직접 의존성 제거
- ClustererProtocol
  - 역할: 클러스터 모드에서만 쓰는 기능 최소 제공
    - map attach/detach
    - 아이템 목록 동기화 (setItems)
    - clear
  - NMFClusterer 직접 의존성 제거

#### (B) Infra/NaverMap
- NaverMapViewAdaptor, NaverMarkerAdaptor, NaverClustererAdaptor
  - 역할: 프로토콜 ↔ NMapsMap SDK 변환
  - **SDK 호출은 어댑터 안에서만 발생**
  - MessageMarkerManager는 어댑터를 통해서만 움직임.
  - 동작 예시
    - NaverMarkerAdapter는 내부에 NMFMarker를 들고 있음.
      * setIcon 호출되면 `marker.iconImage = NMFOverlayImage(...)`로 바꿔줌.
      * setOnTap 호출되면 `marker.touchHandler = ...`로 연결해줌.
    * NaverMapViewAdapter는 내부에 NMFMapView를 들고 있는 wrapper
    * NaverClustererAdapter는 내부에 NMCClusterer를 들고 있고, ClustererPort API로만 조작되게 함.
- MarkerFactory, ClustererFactory
  - 역할: MessageMarkerManager가 직접 SDK 객체를 생성하지 않도록 생성 책임 분리
  - 이전: 테스트에서 실제 마커를 만들기 어렵고, MessageMarkerManager가 NMFMarker() 등을 직접 호출하면 의존이 생김.
  - 따라서 생성 책임을 팩토리로 밀어내고, 테스트에서 Spy/Stub 팩토리를 주입할 수 있도록 함.

#### 핵심 변경점
1. **마커 생성 로직을 팩토리로 분리: MarkerFactory, ClustererFactory**
   - **이전**: 매니저 내부에서 `NMFMarker(...)` 직접 생성
   - **이후**: `markerFactory.makeMarker(coordinate:)`로 생성
   - -> 마커 생성/세부 설정(anchor/zIndex/flat 등)은 **NaverMarkerFactory 구현체**로 이동했다.
2. **지도 attach/detach를 MapViewProtocol로 통일**
   - **이전**: `marker.mapView = naverMapView.mapView` 같은 형태
   - **이후**: `MarkerProtocol.setAttached(to: MapViewProtocol?)`
3. **클러스터 모드 토글 로직을 ‘모드 전환 + sync’로 분리**
   - 줌 레벨이 임계값 이하이면 클러스터 모드 on
   * on 시: 기존 마커 detach → clusterer attach → items sync
   * off 시: clusterer detach → 기존 마커 attach 복구
   ```swift
   func updateClusterModeIfNeeded(zoomLevel: Double) {
    	let shouldCluster = zoomLevel <= clusterMaxZoom
    	...
   	 setClusterMode(shouldCluster, mapView: mapView)
   }
   ```
4. **클러스터 아이템 생성은 SDK 독립 타입으로 구성**
   - `ClusterItem(id:coordinate:tag:)`로만 생성하고, SDK 변환(NMGLatLng 등)은 **NaverClustererAdapter** 내부에서만 수행한다.
   ```swift
   items.append(
     ClusterItem(
    	id: stableClusterId(for: groupKey),
    	coordinate: coord,
    	tag: ClusterItemTag.place
     )
   )
   clusterer.setItems(items)
   ```

### 3. 동작 동일성 테스트 코드 작성
<img width="800" alt="리팩터링이전 테스트 성공" src="https://github.com/user-attachments/assets/b5773454-12a6-49b3-a352-82c33a0412a6" />

-> 테스트 성공 확인

### 4. MessageMarkerManager 책임 분리 및 코드 정리
### 목표
지도 마커 로직이 MessageMarkerManager 단일 파일에 과도하게 몰려있어 테스트가 어렵고, 책임이 섞여있고, 탭 전환/클러스터 전환과 같은 상태 변화에서 버그가 발생할 가능성이 높았다.

이에 **순수로직 ↔ UIKit/맵 렌더링/Task를 분리**하고
각 기능을 작은 객체들로 나눠 **테스트 가능성 + 안정성 + 유지보수성**을 높이는 방향으로 리팩터링을 진행하였다.

### 4-1) 사용 안되는 코드 정리
* 기존 MessageMarkerManager 내부에 누적되어 있던 레거시 코드/중복 코드 정리
* 더 이상 사용되지 않는 분기 제거
* 책임 분리 이후 manager가 직접 처리할 필요 없는 부분을 타 객체로 위임하도록 구조 변경

### 4-2) MessageMarkerManager 책임 분리
1. **(A) 그룹핑/스냅샷 생성 + (B) diff 계산 로직 분리**
   - 메시지 리스트 변화에 대해 **어떤 마커가 추가/삭제/변경되어야 하는지**를 UI와 무관한 **순수 로직**으로 분리
     1) **MessageMarkerSnapshotBuilder**
        * 메시지 배열을 입력 받아 마커 단위로 그룹핑한 스냅샷 생성
     2) **MessageMarkerDiffCalculator**
        - old/new snapshot을 비교하여 diff 계산
2. **(C) 렌더 스킵 규칙 판단 로직 분리** 
   1) Signature 계산
      - `MessageMarkerRenderPolicy.makeSignature(markerType:messages:)`
   2) 렌더 여부 결정
      - `MessageMarkerRenderPolicy.decide(markerType:messages:lastSignature:hasFadedIn:hasAnimationState:)`
        - 동일 시그니처면 스킵
        - rotating/stack + (애니메이션 상태 있음) + (hasFadedIn) 이면 초기 렌더로 덮어쓰지 않음
3. **렌더 Task/fade/최신만 반영/교체 검증 로직 분리**
   - MessageMarkerManager는 결정 + 상태 관리만 수행
   - **이미지 렌더 실행/적용**은 전담 객체가 수행
     1) **MarkerRenderScheduler**: Task 누적 방지, 최신만 반영, marker 교체 검증, fade
        - MessageMarkerManager는 scheduler.scheduleInitialRender(…)만 호출
     2) **FadeAnimator**: fade 구현을 DI로 분리하여 테스트 가능하도록 변경
        - 실제: 실제 프레임 기반 fade 적용
        - 테스트: 즉시 적용 (Sleep 제거)
4. **마커 생명주기 관리(생성, 보관, 찾기, 삭제, 전체 attach/detach) 책임 분리**
   - **MessageMarkerManager는 어떤 마커가 필요한지(정책/오케스트레이션)만 결정**
   - **MarkerRegistry는 마커를 어떻게 관리할지(상태, 수명, 일괄 처리) 맡음.**
     1) 마커 캐시 (저장소)
        - 기존: MessageMarkerManager가 `markers: [MarkerGroupKey: MarkerProtocol]` 직접 관리
        * 분리 후: Registry가 markers를 소유하고 Manager는 키로 가져오기만 함.
        * → **마커 상태를 한 곳에서만** 관리하게 됨.
     2) 재사용/생성 (getOrCreate)
        - 기존 매니저 내부의 `if let existing = markers[key] { ... } else { create...; markers[key] = ... }` 패턴을 레지스트리로 옮김.
        - 마커가 이미 존재하면 재사용, 없으면 생성
     3) attach/detach 일괄 처리
        - 클러스터 모드로 전환하며 반복적으로 수행되던 모든 마커 detach/모든 마커 attach 복원 동작 -> MarkerRegistry로 캡슐화
     4) 수명 관리 (remove/removeAll)
        - `remove(key:)`, `removeAll()`, `allKeys`, `marker(for:)` / `currentMarker(for:)`의 관리 기능
        - 매니저는 ‘삭제해야 한다’는 결정만 수행, 실제 삭제는 레지스트리로 위임.
5. **(D) 클러스터 관련 코드 분리**
   - **줌/모드에 따라 개별 마커/클러스터 마커 중 무엇을 표시할지 결정**하고, **클러스터러에 넣을 아이템을 최신 상태로 유지**하는 책임이 분리됨.
     1) **클러스터 모드 상태 머신 (모드 전환 규칙)**
        - `zoomLevel <= clusterMaxZoom`이면 클러스터 ON, 아니면 OFF
        * **현재 모드(isClusterMode)** 를 가지고 있다가 같은 모드면 아무 것도 안 함, 바뀌면 전환 수행
        * -> 이 판단/상태 관리가 MarkerClusterController.isClusterMode + updateModeIfNeeded()로 이동.
     2) **클러스터 모드 상호 전환 시 수행되는 작업 내용 및 순서 보장**
        - 클러스터 ON/OFF가 바뀔 때 무엇을 어떤 순서로 해야 하는지(절차/순서) 컨트롤러에서 책임 담당, 매니저는 전환하라고만 말함.
          - ON일 때
            1. 개별 마커 전부 숨김(detachAll)
            2. clusterer attach
            3. items 동기화(setItems)
          - OFF일 때
            1. clusterer detach
            2. 개별 마커 복원(attachAll)
     3) **store → ClusterItem 변환(아이템 빌드) 책임 (ClusterItemsBuilder)**
        * `placeMessagesByCoord, noPlaceMessagesByCoord`를 순회해서 비어있지 않은 좌표 고르기
        * `ClusterItem(id:coordinate:tag:)` 배열을 만든 뒤 정렬
        - -> Manager는 **store를 들고만 있고**, “이 store로 items 만들어서 반영해줘”만 함.
     4) **클러스터 ID 전략(Stable ID 생성 규칙) (ClusterIdProvider)**
        - `stableClusterId(for:)`의 quantize/bit-pack 로직을 프로바이더로 분리
6. **클러스터 컨트롤러 이벤트 기반 개선**
   - 마커 매니저가 직접 클러스터 모드인지 체크하고 분기하면 의존성이 강해짐.
   - 개선
     - Manager는 스냅샷 갱신 이벤트만 전달: `clusterController.onSnapshotUpdated(placeStore:noPlaceStore:)`
     * Controller가 내부에서 isClusterMode를 확인하여 필요할 때만 sync 수행
7. **탭 정책 분리**
   - 마커 탭 UX 룰이 변경될 때마다 매니저 코드가 바뀌지 않도록 함.
   - 마커 매니저는 **탭 시 최신 메시지를 넘기는 책임까지만 가짐.**
   - **이 탭이 place/noPlace 탭인지 무시할지** 결정(UI/UX 룰)은 정책 객체(**MarkerTapRoutingPolicy**)가 책임을 가짐.

### 4-3) 다이어그램
#### 전체 컴포넌트 관계도
```mermaid
flowchart LR
  MVC[MapViewController] -->|loadMessages / onViewWillAppear / updateClusterModeIfNeeded| MMM[MessageMarkerManager]

  MMM -->|A snapshot build| SSB[MessageMarkerSnapshotBuilder]
  MMM -->|B diff calc| DFC[MessageMarkerDiffCalculator]
  MMM -->|C render decision| RPL[MessageMarkerRenderPolicy]

  MMM -->|marker lifecycle| REG[MarkerRegistry]
  MMM -->|cluster mode state| CLU[MarkerClusterController]
  MMM -->|render scheduling| SCH[MarkerRenderScheduler]
  MMM -->|tap route decision| TAP[MarkerTapRoutingPolicy]

  CLU -->|build cluster items| CIB[ClusterItemsBuilder]
  CLU -->|create clusterer| CF[ClustererFactory]
  CF --> CP[ClustererProtocol]
  CIB --> CP

  SCH -->|render image| RND[BubbleImageRenderer]
  SCH -->|fade apply| FAD[FadeAnimator]

  REG -->|attach detach via| ATT[MarkerAttaching]
  MMM -.implements.-> ATT

  subgraph PureLogic["Pure Logic"]
    SSB
    DFC
    RPL
    TAP
    CIB
  end

  subgraph Runtime["Runtime Side Effects"]
    REG
    CLU
    SCH
    RND
    FAD
    CP
  end

```

#### 전체 구조
```mermaid
flowchart LR
  A[MapViewController] -->|화면 진입| B[MessageMarkerManager]
  A -->|메시지 로드| B
  A -->|줌 변경| B
  A -->|애니메이션 틱| B

  B --> C1[스냅샷 생성기]
  B --> C2[Diff 계산기]
  B --> C3[렌더 정책]
  B --> C4[마커 레지스트리]
  B --> C5[클러스터 컨트롤러]
  B --> C6[렌더 스케줄러]
  B --> C7[탭 라우팅 정책]

  C1 --> D1[그룹핑 규칙]
  C2 --> D2[Added Changed Removed 계산]
  C3 --> D3[시그니처 비교 후 렌더 결정]

  C4 --> E1[마커 생성]
  C4 --> E2[마커 재사용]
  C4 --> E3[마커 삭제]
  C4 --> E4[전체 attach detach]

  C5 --> F1[클러스터 모드 ON OFF]
  C5 --> F2[클러스터 아이템 빌드]
  C5 --> F3[clusterer attach detach]
  C5 --> F4[items setItems 동기화]

  C6 --> G1[이미지 렌더링 요청]
  C6 --> G2[Task 누적 방지]
  C6 --> G3[최신 렌더만 반영]
  C6 --> G4[마커 교체 검증]
  C6 --> G5[fade 적용]
```

#### 데이터 흐름 중심 다이어그램 (메시지 -> 스냅샷 -> diff -> 마커)
```mermaid
flowchart TD
  M[메시지 배열] --> S[스냅샷 생성]
  S -->|placeStore| PS[Place Store]
  S -->|noPlaceStore| NS[NoPlace Store]
  S --> K[Key Set 생성]

  S --> D[Diff 계산]
  D --> Rm[Removed Keys]
  D --> Ad[Added Keys]
  D --> Ch[Changed Keys]

  Rm --> X[마커 제거]
  Ad --> U[마커 업데이트]
  Ch --> U[마커 업데이트]

  U --> R[렌더 정책 판단]
  R -->|스킵| Skip[아무것도 안함]
  R -->|필요| Render[렌더 스케줄러 호출]
```

#### 클러스터 모드 전환 다이어그램 (줌 기준)
```mermaid
flowchart TD
  Z[줌레벨 변경] --> C[MarkerClusterController.updateModeIfNeeded]

  C --> Q{zoom <= maxZoom 인가}
  Q -->|Yes| ON[클러스터 ON]
  Q -->|No| OFF[클러스터 OFF]

  ON --> A1[개별 마커 숨김 detachAll]
  ON --> A2[clusterer attach]
  ON --> A3[캐시 기반 items setItems]

  OFF --> B1[clusterer detach]
  OFF --> B2[개별 마커 복원 attachAll]
```

#### 렌더 스킵 정책 다이어그램 (시그니처 기반)
```mermaid
flowchart TD
  I[현재 상태 markerType + messages] --> Sig[Signature 계산]

  Sig --> Cmp{이전 Signature 와 같나}
  Cmp -->|Yes| Skip[렌더 스킵]
  Cmp -->|No| Next[추가 판단]

  Next --> Anim{rotating 또는 stack 인가}
  Anim -->|No| Render[초기 렌더 수행]
  Anim -->|Yes| Fade{이미 fadedIn 인가}
  Fade -->|No| Render
  Fade -->|Yes| State{애니메이션 상태가 이미 있나}
  State -->|Yes| Skip2[초기 렌더 덮어쓰기 스킵]
  State -->|No| Render
```

#### 렌더 스케줄러 동작 다이어그램 (Task 누적 방지, 최신만 반영)
```swift
flowchart TD
  Req[초기 렌더 요청] --> Cancel[이전 Task 취소]
  Cancel --> Start[새 Task 시작]
  Start --> Img[이미지 렌더 수행]
  Img --> Check{현재 마커가 그대로인가}

  Check -->|No| Drop[적용 금지]
  Check -->|Yes| Fade[FadeAnimator 적용]
  Fade --> Apply[marker.icon 적용 완료]
```

### 5. 기존과 동일한지 테스트 재수행
리팩터링으로 파일 구조가 변화함에 따라, 마커 매니저가 기존과 달리 오케스트레이션(결정, 상태관리)만 제대로 담당하고 있는지 확인하기 위하여 테스트 코드를 일부 수정하여 기존과 동작이 동일한지 테스트하였다.

<img width="800" alt="리팩터링이후 테스트 성공" src="https://github.com/user-attachments/assets/8b73e53a-c53c-4c26-846c-48ded1bb5ec2" />

-> 기존과 동작 동일 및 테스트 성공 확인 완료
