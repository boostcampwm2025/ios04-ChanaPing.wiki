> 작성자: 박하연  
> 관련 PR: https://github.com/boostcampwm2025/ios04-ChanaPing/pull/290

## SwiftData 구성 요소 & 역할

SwiftData는 간단하게 “모델 정의(`Schema`) + 저장소(`ModelContainer`) + 작업 단위(`ModelContext`) + 쿼리(`Descriptor`)”로 이해하면 됩니다.

SwiftUI와 호환성이 좋아서 View에서 매크로(`@Query`)를 이용해 SwiftData로 저장된 데이터를 바로 반영하는 방법이 잘 구현되어 있어요.

하지만, 우리는 클린 아키텍쳐를 따르고 있어 View단에서 직접 데이터에 접근하지 않기 때문에 Descriptor로 쿼리를 진행합니다.

- **`@Model`**
    - 영속화할 모델을 선언하는 매크로
    - 이 타입들이 스키마의 구성요소가 됨 (Core Data의 Entity에 해당)
- **`Schema`**
    - 어떤 `@Model` 타입들이 저장소에 포함되는지 선언하는 스키마 집합
    - App에서 `ModelContainer`를 만들 때 사용
- **`ModelContainer`**
    - 저장소(persistent store) 구성 + 스키마를 묶는 “데이터베이스 핸들”
    - App 진입 시 1회 생성해서 주입하는 것이 일반적이라고 함
- **`ModelContext`**
    - SwiftData의 핵심!
    - 모델의 라이프사이클을 관리 + **insert/update/delete와 save를 수행하는 ‘작업 단위(Unit of Work)’**
    - 컨텍스트 기반으로 변경을 추적하고 `save()`로 영속화

### SwiftData 세팅

#### 모델 구현

```swift
import Foundation
import SwiftData

@Model
final class MessageModel {
    @Attribute(.unique) var id: UUID
    @Attribute(originalName: "created_at") var createdAt: Date
    var content: String
    var latitude: Double
    var longitude: Double
    var address: String
    var place: PlaceModel?
    ...
}
```

- key 로 사용할 속성을 @Attribute로 선언해주고 (.unique)를 추가해서 유일한 키라는 것을 나타내줍니다.

#### 스키마/컨테이너 정의

```swift
let schema = Schema([
    PlaceModel.self,
    MessageModel.self
])

let config = ModelConfiguration(
    schema: schema,
    isStoredInMemoryOnly: false,
    allowsSave: true
)

let container = try ModelContainer(for: schema, configurations: [config])
```

- App 시작 시점에 스키마를 정의하고 컨테이너 만들기
- 컨테이너가 만들어지는 순간, 시뮬레이터 경로에 default.store가 생성됨
  <img width="1023" height="190" alt="image" src="https://github.com/user-attachments/assets/768870c0-0683-4085-b583-d1c50a0251c5" />

#### Predicate

- `#Predicate { ... }`는 SwiftData/Foundation의 타입 세이프 프레디케이트 매크로
- 런타임 문자열(NSPredicate)보다 안전한 쿼리를 만들 수 있게 함
- 다만, **지원 제약이 꽤 있고(특히 Optional/Relationship/캡처), 컴파일 에러/런타임 크래시 형태로 나타나기 쉬워** 트러블슈팅 포인트가 됨!!!! 밑에 트러블슈팅 참고