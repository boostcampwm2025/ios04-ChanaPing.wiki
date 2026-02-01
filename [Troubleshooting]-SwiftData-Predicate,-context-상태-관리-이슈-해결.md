> 작성자: 박하연

## Predicate(#Predicate) 이슈 (aka. placeIdValue를 따로 둔 이유)

```swift
var descriptor = FetchDescriptor<MessageModel>( 
		predicate: #Predicate { message in
				message.place?.id == placeIdValue
		},
		sortBy: [SortDescriptor(\.createdAt, order: .reverse)]
)

// 오류나는 부분

Foundation.Predicate({ message in
    PredicateExpressions.build_Equal(
        lhs: PredicateExpressions.build_flatMap(
            PredicateExpressions.build_KeyPath(
                root: PredicateExpressions.build_Arg(message),
                keyPath: \.place
            )
        ) {
            PredicateExpressions.build_KeyPath(
                root: PredicateExpressions.build_Arg($0),
                keyPath: \.id
            )
        },
        rhs: PredicateExpressions.build_KeyPath(
            root: PredicateExpressions.build_Arg(placeID),
            keyPath: \.value
        )
    )
})
```

```swift
let placeIdValue: String? = placeID.value // 이 친구를 따로 두게 되었습니다
let descriptor = FetchDescriptor<MessageModel>(
    predicate: #Predicate { message in
        message.place?.id == placeIdValue
    }
)
```

## 문제 상황 1

빌드 에러 — OptionalFlatMap / StandardPredicateExpression 변환 실패

### 원인

- 옵셔널 관계(`place?`) + 그 내부 필드 접근(`id`)
- RHS가 커스텀 타입 프로퍼티 접근(예: `placeID.value`) 조합에서 매크로가 표준 predicate expression으로 변환 못함

### 해결책

- RHS를 predicate 밖에서 “단순 상수”로 만들고 캡처 (`let placeIdValue = ...`)
- 필요 시 optional 처리 로직을 predicate 바깥에서 정리

## 문제 상황 2

“Predicate does not support keypaths with multiple components” 류의 크래시/에러

### 원인

옵셔널 체이닝/다중 컴포넌트 keypath에서 제약이 드러남

### 해결

임시 변수를 predicate 바깥으로 뺌

---

## 문제 상황 : SwiftData Create가 저장되지 않음

- `create()`가 정상 실행되고 `context.save()`도 호출되었으나
- 실제 store(`default.store`)에는 데이터가 저장되지 않음
- `fetchCount` 결과가 `0 → 0`으로 유지됨

### 원인

```swift
private var context: ModelContext {
	ModelContext(container)
}
```

- `context`를 computed property로 두고 `create()` 내부에서 **여러 번 접근**
- 결과적으로:
    - `insert`는 Context A
    - `save`는 Context B
    - `fetch`는 Context C
        
        → **동일 트랜잭션이 아니어서 변경사항이 저장되지 않음**
        

### 해결

- **함수 단위로 Context를 1회 생성**
- 해당 Context를 insert / save / fetch / count까지 **일관되게 사용**

```swift
private func makeContext() -> ModelContext {
    guard let container else {
        fatalError("MessageSwiftDataStorage not configured. Call configure(container:) at app launch.")
    }
    return ModelContext(container)
}

func create(for message:CreateMessageRequestDTO) async throws {
	let context = ModelContext(container)
	
	let newMessage = message.toModel(placeData: placeData)
	    context.insert(newMessage)
	try context.save()
}
```