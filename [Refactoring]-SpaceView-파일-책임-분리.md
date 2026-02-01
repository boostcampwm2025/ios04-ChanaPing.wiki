> 작성자: 박하연  
> 관련 PR: https://github.com/boostcampwm2025/ios04-ChanaPing/pull/315

<details>
<summary> <h2> 리팩토링 이전 코드 </h2> </summary>

```swift

import SwiftUI

struct SpaceView: View {

    @EnvironmentObject private var locationProvider: LocationProvider
    @StateObject private var store: SpaceStore
    @State private var domeEnvironment: DomeEnvironment
    @State private var rotationCamera: RotationCamera

    @State private var spaceRootEntity: Entity?
    @State private var messageBubbleTemplateEntity: Entity?

    @State private var messageBubbleRootByID: [MessageID: Entity] = [:]

    @State private var syncTask: Task<Void, Never>?

    private let place: Place
    private let onNavigate: (Coordinate, Place) -> Void
        onNavigate: @escaping (Coordinate, Place) -> Void
    ) {
        _store = StateObject(wrappedValue: store)
        _rotationCamera = State(
            initialValue: RotationCamera(
                position: .init(x: 0, y: 0.7, z: 0),    // 카메라 시작 위치 (돔 중심에서 약간 위)
                rotateSensitivity: 0.003                // 회전 민감도 (값이 클수록 더 빠르게 회전)
            )
        )
        _domeEnvironment = State(initialValue: domeEnvironment)
        self.place = place
        self.onNavigate = onNavigate
    }
            RealityView { content in
                // 가상 카메라 모드 설정 (AR이 아닌 3D 공간)
                content.camera = .virtual
                configureSpace(content: content)
            }
            .gesture(
                DragGesture()
                    .onChanged { value in
                        AppLog.debug(
                            "Drag changed: start=\(value.startLocation) loc=\(value.location) translation=\(value.translation)",
                            category: .space
                        )
                        rotationCamera.handleDrag(
                            translationX: Float(value.translation.width),
                            translationY: Float(value.translation.height)
                        )
                    }
                    .onEnded { _ in
                        rotationCamera.endDrag()
                    }
            )
            .ignoresSafeArea()

            await store.send(intent: .onAppear(placeID: place.id))
        }
        .onChange(of: store.state.messages.map(\.id)) {
            let snapshot = store.state.messages
            syncIfPossible(messages: snapshot)
        }
    }
}

// MARK: - Dome UI (배경 돔 로딩/표현)

extension SpaceView {
    private func configureSpace(content: RealityViewCameraContent) {
        guard spaceRootEntity == nil else { return }

        Task {
            do {
                // SpaceRoot 생성: 돔/버블 오브젝트를 한 곳에 묶는 컨테이너
                let root = Entity()
                root.name = "SpaceRoot"
                content.add(root)

                await MainActor.run {
                    spaceRootEntity = root
                }

                // 돔 배경 로드
                let domeEntity = try await Entity(named: "Dome.usdz")
                domeEntity.name = "Dome"
                root.addChild(domeEntity)
                configureDomeSurface(domeEntity: domeEntity)
                configureGroundSurface(domeEntity: domeEntity)

                // 메시지 버블 로드
                let messageEntity = try await Entity(named: "Message.usdz")
                messageEntity.name = "MessageBubble"

                await MainActor.run {
                    messageBubbleTemplateEntity = messageEntity
                    let snapshot = store.state.messages
                    syncIfPossible(messages: snapshot)
                }

                // 카메라 추가
                AppLog.debug("RotationCamera: will add to scene", category: .space)
                rotationCamera.addToScene(content)
                AppLog.debug("RotationCamera: did add to scene", category: .space)
            } catch {
                AppLog.error(
                    "Failed to load dome entity",
                    category: .space,
                    error: error
                )
            }
        }
    }

    private func configureShaderMaterial(
        on parent: Entity,
        surfaceName: String,
        category: LogCategory = .resource,
        configure: (inout ShaderGraphMaterial) throws -> Void
    ) {
        guard let surfaceEntity = parent.findEntity(named: surfaceName) else {
            AppLog.warn(
                "Surface entity '\(surfaceName)' not found",
                category: category
            )
            return
        }

        guard
            let model = surfaceEntity.components[ModelComponent.self],
            var material = model.materials.first as? ShaderGraphMaterial
        else {
            AppLog.warn(
                "ShaderGraphMaterial not found on '\(surfaceName)'",
                category: category
            )
            return
        }

        do {
            try configure(&material)
            surfaceEntity.components[ModelComponent.self]?.materials = [material]
        } catch {
            AppLog.error(
                "Failed to configure material on '\(surfaceName)'",
                category: category,
                error: error
            )
        }
    }

    private func configureDomeSurface(domeEntity: Entity) {
        let gradientPair = DomeColor.colors(for: domeEnvironment.dayPart)

        configureShaderMaterial(
            on: domeEntity,
            surfaceName: "Dome_01",
            category: .resource
        ) { material in
            try material.setParameter(
                name: "topColor",
                value: .color(gradientPair.top)
            )

            try material.setParameter(
                name: "bottomColor",
                value: .color(gradientPair.bottom)
            )
        }
    }

    private func configureGroundSurface(domeEntity: Entity) {
        let gradientPair = DomeColor.colors(for: domeEnvironment.dayPart)

        configureShaderMaterial(
            on: domeEntity,
            surfaceName: "Ground_01",
            category: .resource
        ) { material in
            try material.setParameter(
                name: "topColor",
                value: .color(gradientPair.top)
            )

            try material.setParameter(
                name: "bottomColor",
                value: .color(gradientPair.bottom)
            )

            try material.setParameter(name: "Density", value: .float(0.6))
            try material.setParameter(name: "Contrast", value: .float(0.2))
            try material.setParameter(name: "TimeSpeed", value: .float(0.3))
        }
    }

}

// MARK: - Message Bubble UI (말풍선/텍스트 생성)

extension SpaceView {
    private enum BubbleSizingTuning {
        static let baseBubbleScale: Float = 0.10                    // 버블 스케일 표준
        static let textScale: Float = 0.50                          // 텍스트 엔티티 스케일
        static let paddingX: Float = 0.10                           // 텍스트 좌우 여백
        static let paddingY: Float = 0.02                           // 텍스트 상하 여백
        static let minUniform: Float = 0.85                         // 버블 최소 크기 제한
        static let maxUniform: Float = 2.2                          // 버블 최대 크기 제한
        static let textContainerWidth: Float = 0.55                 // 텍스트 최대 넓이
        static let textContainerHeight: Float = 0.18                // 텍스트 최대 높이
        static let statusLineHeight: Float = 0.006                  // 상태 라인 두께
        static let statusLineWidthRatioToBubble: Float = 0.20       // 버블 폭 대비 라인 폭 비율
        static let statusLineTopInsetRatioToBubble: Float = 0.20    // 버블 상단에서 아래로 내릴 비율
        static let entityForwardPadding: Float = 0.01               // 텍스트보다 약간 앞(z+)으로
        static let recentThresholdSeconds: TimeInterval = 20 * 60
    }

    private func syncIfPossible(messages: [Message]) {
        guard let root = spaceRootEntity else { return }
        guard messageBubbleTemplateEntity != nil else { return }

        syncTask?.cancel()

        syncTask = Task { @MainActor in
            guard !Task.isCancelled else { return }
            syncMessageBubbles(to: root, messages: messages)
        }
    }

    private func syncMessageBubbles(to root: Entity, messages: [Message]) {
        guard let messageBubbleTemplateEntity = messageBubbleTemplateEntity else { return }

        let incomingMessageIDSet = Set(messages.map(\.id))
        let existingMessageIDSet = Set(messageBubbleRootByID.keys)
        let messageIDSetToRemove = existingMessageIDSet.subtracting(incomingMessageIDSet)
        let messageIDSetToAdd = incomingMessageIDSet.subtracting(existingMessageIDSet)

        for messageID in messageIDSetToRemove {
            removeMessageBubble(messageID: messageID)
        }

        for messageID in messageIDSetToAdd {
            guard let message = messages.first(where: { $0.id == messageID }) else { continue }

            addMessageBubble(
                to: root,
                message: message,
                messageBubbleTemplateEntity: messageBubbleTemplateEntity
            )
        }
    }

    private func removeMessageBubble(messageID: MessageID) {
        guard let bubbleRootEntity = messageBubbleRootByID[messageID] else { return }
        bubbleRootEntity.removeFromParent()
        messageBubbleRootByID[messageID] = nil
    }

    private func addMessageBubble(to root: Entity, message: Message, messageBubbleTemplateEntity: Entity) {
        let bubblePlacer = BubblePlacer()

        // 텍스트 가공 및 생성
        let processedText = arrangeText(message.content)
        let textEntity = makeTextEntity(processedText)

        // 중앙 정렬 보정
        centerTextEntity(textEntity)

        // 버블 루트 (전체 billboard 대상)
        let bubbleRootEntity = Entity()
        bubbleRootEntity.name = "MessageBubble-\(message.id.value.uuidString)"
        bubbleRootEntity.components.set(BillboardComponent())

        // 버블 랜덤 배치
        bubbleRootEntity.position = bubblePlacer.randomPositionInsideHemisphere(
            radiusRange: 1.4...1.7,
            yRange: 0.5...1.1,
            minimumDistanceFromCenter: 1.3,
            minimumDistanceFromViewAxis: 0.25,
            maxAttempts: 60
        )

        // messageBubbleTemplateEntity 복제
        let bubbleBubbleEntity = messageBubbleTemplateEntity.clone(recursive: true)
        bubbleBubbleEntity.name = "MessageModel-\(message.id.value.uuidString)"

        // 텍스트에 맞는 uniform 배율 계산
        let multiplier = uniformMultiplierToFitText(
            textEntity: textEntity,
            bubbleEntity: messageBubbleTemplateEntity
        )

        // 엔티티 크기 조절
        let finalScale = BubbleSizingTuning.baseBubbleScale * multiplier
        bubbleBubbleEntity.scale = SIMD3<Float>(repeating: finalScale)

        // Entity 계층 구성: (루트) - (버블) + (텍스트)
        bubbleRootEntity.addChild(bubbleBubbleEntity)
        bubbleRootEntity.addChild(textEntity)

        // 텍스트를 버블 앞쪽으로 배치
        placeTextInFrontOfBubble(textEntity, bubbleEntity: bubbleBubbleEntity)

        // 최근/일반 메시지 상태 라인 추가 (버블 내부)
        let isRecent = isRecentMessage(message)
        attachStatusLine(to: bubbleRootEntity, bubbleEntity: bubbleBubbleEntity, isRecent: isRecent)

        // 씬에 추가
        root.addChild(bubbleRootEntity)

        // 추적 저장
        messageBubbleRootByID[message.id] = bubbleRootEntity
    }

    private func arrangeText(_ text: String) -> String {
        let words = text.split(separator: " ").map(String.init)

        if text.count >= 10 && words.count >= 2 {
            let target = text.count / 2
            var bestIndex = 1
            var bestDiff = Int.max
            var prefixCount = 0

            for index in 1..<words.count {
                // index 개 단어를 첫 줄에 넣었을 때 길이
                prefixCount = words[0..<index].joined(separator: " ").count
                let diff = abs(prefixCount - target)

                if diff < bestDiff {
                    bestDiff = diff
                    bestIndex = index
                }
            }

            let first = words[0..<bestIndex].joined(separator: " ")
            let second = words[bestIndex...].joined(separator: " ")

            return "\(first)\n\(second)"
        }

        return text
    }

    private func makeTextEntity(_ text: String) -> ModelEntity {
        let mesh = MeshResource.generateText(
            text,
            extrusionDepth: 0.001,
            font: .systemFont(ofSize: 0.05, weight: .semibold),
            containerFrame: CGRect(
                x: 0,
                y: 0,
                width: CGFloat(BubbleSizingTuning.textContainerWidth),
                height: CGFloat(BubbleSizingTuning.textContainerHeight)
            ),
            alignment: .center,
            lineBreakMode: .byWordWrapping
        )

        var material = SimpleMaterial()
        material.color = .init(tint: .black.withAlphaComponent(0.95), texture: nil)
        material.roughness = .float(1.0)
        material.metallic = .float(0.0)

        let textEntity = ModelEntity(mesh: mesh, materials: [material])

        // 메시지 텍스트 크기 조절
        textEntity.scale = SIMD3<Float>(repeating: BubbleSizingTuning.textScale)

        return textEntity
    }

    private func centerTextEntity(_ textEntity: ModelEntity) {
        let bounds = textEntity.visualBounds(relativeTo: nil)
        let center = bounds.center

        // 텍스트 로컬 중심을 원점으로 오게 보정
        textEntity.position = SIMD3<Float>(
            -center.x,
            -center.y,
            -center.z
        )
    }

    private func uniformMultiplierToFitText(textEntity: ModelEntity, bubbleEntity: Entity) -> Float {
        let textBounds = textEntity.visualBounds(relativeTo: nil)
        let text = textBounds.extents

        let base = bubbleBaseSize(entity: bubbleEntity)
        let baseWidth = max(base.x, 0.0001)
        let baseHeight = max(base.y, 0.0001)

        let neededWidth = text.x + BubbleSizingTuning.paddingX
        let neededHeight = text.y + BubbleSizingTuning.paddingY

        let widthMultiplier = neededWidth / baseWidth
        let heightMultiplier = neededHeight / baseHeight

        let raw = max(widthMultiplier, heightMultiplier)

        return min(max(raw, BubbleSizingTuning.minUniform), BubbleSizingTuning.maxUniform)
    }

    private func bubbleBaseSize(entity: Entity) -> SIMD2<Float> {
        let bubble = entity.clone(recursive: true)
        bubble.scale = SIMD3<Float>(repeating: BubbleSizingTuning.baseBubbleScale)

        let bounds = bubble.visualBounds(relativeTo: nil)
        let extents = bounds.extents

        return SIMD2<Float>(extents.x, extents.y)
    }

    private func placeTextInFrontOfBubble(_ textEntity: ModelEntity, bubbleEntity: Entity) {
        let bounds = bubbleEntity.visualBounds(relativeTo: nil)
        let extents = bounds.extents

        // 모델의 ‘두께(깊이)’ 절반 정도 + 패딩만큼 앞으로
        let frontOffset = (extents.z * 0.5) + BubbleSizingTuning.entityForwardPadding

        textEntity.position += SIMD3<Float>(0, 0, frontOffset)
    }

    private func isRecentMessage(_ message: Message, now: Date = .now) -> Bool {
        now.timeIntervalSince(message.createdAt) < BubbleSizingTuning.recentThresholdSeconds
    }

    private func attachStatusLine(
        to bubbleRootEntity: Entity,
        bubbleEntity: Entity,
        isRecent: Bool
    ) {
        // 최근/일반 전환 대응
        for child in bubbleRootEntity.children where child.name == "StatusLine" {
            child.removeFromParent()
        }

        // 버블 bounds를 기준으로 라인 폭/위치 계산
        let bubbleBounds = bubbleEntity.visualBounds(relativeTo: nil)
        let bubbleExtents = bubbleBounds.extents

        let lineWidth = bubbleExtents.x * BubbleSizingTuning.statusLineWidthRatioToBubble
        let lineEntity = makeStatusLineEntity(isRecent: isRecent, width: lineWidth)

        let lineY = (bubbleExtents.y * 0.5) - (bubbleExtents.y * BubbleSizingTuning.statusLineTopInsetRatioToBubble)
        let lineZ = (bubbleExtents.z * 0.5) + BubbleSizingTuning.entityForwardPadding

        lineEntity.position = SIMD3<Float>(0, lineY, lineZ)
        bubbleRootEntity.addChild(lineEntity)
    }

    private func makeStatusLineEntity(isRecent: Bool, width: Float) -> ModelEntity {
        let mesh = MeshResource.generatePlane(
            width: max(width, 0.001),
            height: BubbleSizingTuning.statusLineHeight,
            cornerRadius: BubbleSizingTuning.statusLineHeight * 0.5
        )

        let tint: UIColor = isRecent ? .orange : .blue
        var material = SimpleMaterial()
        material.color = .init(tint: tint, texture: nil)
        material.roughness = .float(0.1)
        material.metallic = .float(0.0)

        let entity = ModelEntity(mesh: mesh, materials: [material])
        entity.name = "StatusLine"
        return entity
    }
}

```

</details>

---

## 기존 SpaceView가 가지고 있던 책임들

`SpaceView`는 아래 책임들을 **한 파일에서 동시에** 수행하고 있는 상태

1. **SwiftUI 화면 조립 (Presentation)**
    - `RealityView` 구성, `WriteButton` overlay, `.task`로 데이터 로드 트리거, `.onChange`로 렌더링 반영 SpaceView
2. **RealityKit 씬 구성 (Scene bootstrap)**
    - `SpaceRoot` 엔티티 생성/등록
    - `Dome.usdz`, `Message.usdz` 로드 및 트리 구성
    - 카메라 엔티티 추가 SpaceView
3. **ShaderGraphMaterial 세팅 (Material configuration) → 5단계**
    - `"Dome_01"`, `"Ground_01"` 서브엔티티 탐색 → `ShaderGraphMaterial` 파라미터 주입(top/bottom color, Density 등)
4. **메시지 버블 생성 (3D UI building) → 3단계**
    - 텍스트 가공/메쉬 생성, 중앙정렬, 버블 복제/스케일 계산, 텍스트 Z 오프셋, status line 등
5. **메시지 버블 동기화 (Stateful sync) → 4단계**
    - incoming/existing 비교(diff) + add/remove + 엔티티 생명주기 관리
6. **카메라 회전/제스처 처리**
    - DragGesture를 받아 `RotationCamera`에 전달, scene에 camera add

## 리팩터링 목표

- **View ⇒ “조립(composition root)” 책임만 지우고**
- RealityKit 관련 상태/규칙/생성/동기화 로직을 분리

### 목표 아키텍처

- `SpaceView`: 화면 조립 + Store 바인딩 + 입력(gesture) 전달 + “언제 sync할지” 트리거만 담당
- `SpaceMaterialConfigurator`: 돔/그라운드 머티리얼 파라미터 세팅 담당
- `SpaceMessageBubbleFactory`: 메시지 1개 → 버블 루트 엔티티 생성 담당
- `SpaceMessageBubbleSynchronizer`: 메시지 배열 스냅샷 → 씬에 add/remove 동기화 담당(상태 보유)

---
## 1단계: 순수로직 분리

```swift
struct TextArranger {
    static func arrangeText(_ text: String) -> String {
        let words = text.split(separator: " ").map(String.init)

        if text.count >= 10 && words.count >= 2 {
            let target = text.count / 2
            var bestIndex = 1
            var bestDiff = Int.max
            var prefixCount = 0

            for index in 1..<words.count {
                // index 개 단어를 첫 줄에 넣었을 때 길이
                prefixCount = words[0..<index].joined(separator: " ").count
                let diff = abs(prefixCount - target)

                if diff < bestDiff {
                    bestDiff = diff
                    bestIndex = index
                }
            }

            let first = words[0..<bestIndex].joined(separator: " ")
            let second = words[bestIndex...].joined(separator: " ")

            return "\(first)\n\(second)"
        }

        return text
    }
}
```

### 어떤 책임을 분리했는가

- arrangeText: 줄바꿈 기준을 잡는 순수로직 분리
    - SpaceView 파일 자체에 의존성이 없는 순수 함수

### 결과

- `/Domain` 으로 로직 자체를 struct로 분리

---

## 2단계: 버블 레이아웃/렌더링 파라미터 분리

```swift
import Foundation

/// 공간 메시지 버블 UI/레이아웃 정책(Policy) & 렌더링 파라미터(Parameters)를 정의하는 모델입니다.
enum SpaceBubbleLayoutPolicy {
    static let baseBubbleScale: Float = 0.10                    // 버블 스케일 표준
    static let textScale: Float = 0.50                          // 텍스트 엔티티 스케일
    static let paddingX: Float = 0.10                           // 텍스트 좌우 여백
    static let paddingY: Float = 0.02                           // 텍스트 상하 여백
    static let minUniform: Float = 0.85                         // 버블 최소 크기 제한
    static let maxUniform: Float = 2.2                          // 버블 최대 크기 제한
    static let textContainerWidth: Float = 0.55                 // 텍스트 최대 넓이
    static let textContainerHeight: Float = 0.18                // 텍스트 최대 높이
    static let statusLineHeight: Float = 0.006                  // 상태 라인 두께
    static let statusLineWidthRatioToBubble: Float = 0.20       // 버블 폭 대비 라인 폭 비율
    static let statusLineTopInsetRatioToBubble: Float = 0.20    // 버블 상단에서 아래로 내릴 비율
    static let entityForwardPadding: Float = 0.01               // 텍스트보다 약간 앞(z+)으로
    static let recentThresholdSeconds: TimeInterval = 20 * 60
}
```

### 어떤 책임을 분리했는가

- 버블 크기/패딩/텍스트 컨테이너/상태라인 비율 등 “레이아웃 정책 값” 분리

### 결과

- 이름 변경 : `BubbleSizingTuning` → `SpaceBubbleLayoutPolicy`
- `SpaceBubbleLayoutPolicy`로 상수 집합을 분리
- Factory가 정책 값을 참조하도록 변경

### 효과

- View에서 “디자인 파라미터”가 사라져 읽기 쉬워짐
- 향후 테스트 혹은 디자인 변경 시 **한 파일에서 집중 관리** 가능

---

## 3단계: 메시지 버블 생성 책임 분리 (Factory)

<details>
<summary> <h3> 메시지 버블 생성 Factory 코드 </h3> </summary>

```swift
import RealityKit
import Foundation
import UIKit

final class SpaceMessageBubbleFactory {
    func makeBubbleRoot(message: Message, templateEntity: Entity) -> Entity {
        let bubblePlacer = BubblePlacer()

        // 텍스트 가공 및 생성
        let processedText = TextArranger.arrangeText(message.content)
        let textEntity = makeTextEntity(processedText)

        // 중앙 정렬 보정
        centerTextEntity(textEntity)

        // 버블 루트 (전체 billboard 대상)
        let bubbleRootEntity = Entity()
        bubbleRootEntity.name = "MessageBubble-\(message.id.value.uuidString)"
        bubbleRootEntity.components.set(BillboardComponent())

        // 버블 랜덤 배치
        bubbleRootEntity.position = bubblePlacer.randomPositionInsideHemisphere(
            radiusRange: 1.4...1.7,
            yRange: 0.5...1.1,
            minimumDistanceFromCenter: 1.3,
            minimumDistanceFromViewAxis: 0.25,
            maxAttempts: 60
        )

        // messageBubbleTemplateEntity 복제
        let bubbleBubbleEntity = templateEntity.clone(recursive: true)
        bubbleBubbleEntity.name = "MessageModel-\(message.id.value.uuidString)"

        // 텍스트에 맞는 uniform 배율 계산
        let multiplier = uniformMultiplierToFitText(
            textEntity: textEntity,
            bubbleEntity: templateEntity
        )

        // 엔티티 크기 조절
        let finalScale = SpaceBubbleLayoutPolicy.baseBubbleScale * multiplier
        bubbleBubbleEntity.scale = SIMD3<Float>(repeating: finalScale)

        // Entity 계층 구성: (루트) - (버블) + (텍스트)
        bubbleRootEntity.addChild(bubbleBubbleEntity)
        bubbleRootEntity.addChild(textEntity)

        // 텍스트를 버블 앞쪽으로 배치
        placeTextInFrontOfBubble(textEntity, bubbleEntity: bubbleBubbleEntity)

        // 최근/일반 메시지 상태 라인 추가 (버블 내부)
        let isRecent = isRecentMessage(message)
        attachStatusLine(
            to: bubbleRootEntity,
            bubbleEntity: bubbleBubbleEntity,
            isRecent: isRecent
        )

        return bubbleRootEntity
    }

    private func bubbleBaseSize(entity: Entity) -> SIMD2<Float> {
        let bubble = entity.clone(recursive: true)
        bubble.scale = SIMD3<Float>(repeating: SpaceBubbleLayoutPolicy.baseBubbleScale)

        let bounds = bubble.visualBounds(relativeTo: nil)
        let extents = bounds.extents

        return SIMD2<Float>(extents.x, extents.y)
    }

    private func makeTextEntity(_ text: String) -> ModelEntity {
        let mesh = MeshResource.generateText(
            text,
            extrusionDepth: 0.001,
            font: .systemFont(ofSize: 0.05, weight: .semibold),
            containerFrame: CGRect(
                x: 0,
                y: 0,
                width: CGFloat(SpaceBubbleLayoutPolicy.textContainerWidth),
                height: CGFloat(SpaceBubbleLayoutPolicy.textContainerHeight)
            ),
            alignment: .center,
            lineBreakMode: .byWordWrapping
        )

        var material = SimpleMaterial()
        material.color = .init(tint: .black.withAlphaComponent(0.95), texture: nil)
        material.roughness = .float(1.0)
        material.metallic = .float(0.0)

        let textEntity = ModelEntity(mesh: mesh, materials: [material])

        // 메시지 텍스트 크기 조절
        textEntity.scale = SIMD3<Float>(repeating: SpaceBubbleLayoutPolicy.textScale)

        return textEntity
    }

    private func centerTextEntity(_ textEntity: ModelEntity) {
        let bounds = textEntity.visualBounds(relativeTo: nil)
        let center = bounds.center

        // 텍스트 로컬 중심을 원점으로 오게 보정
        textEntity.position = SIMD3<Float>(
            -center.x,
            -center.y,
            -center.z
        )
    }

    private func uniformMultiplierToFitText(textEntity: ModelEntity, bubbleEntity: Entity) -> Float {
        let textBounds = textEntity.visualBounds(relativeTo: nil)
        let text = textBounds.extents

        let base = bubbleBaseSize(entity: bubbleEntity)
        let baseWidth = max(base.x, 0.0001)
        let baseHeight = max(base.y, 0.0001)

        let neededWidth = text.x + SpaceBubbleLayoutPolicy.paddingX
        let neededHeight = text.y + SpaceBubbleLayoutPolicy.paddingY

        let widthMultiplier = neededWidth / baseWidth
        let heightMultiplier = neededHeight / baseHeight

        let raw = max(widthMultiplier, heightMultiplier)

        return min(max(raw, SpaceBubbleLayoutPolicy.minUniform), SpaceBubbleLayoutPolicy.maxUniform)
    }

    private func placeTextInFrontOfBubble(_ textEntity: ModelEntity, bubbleEntity: Entity) {
        let bounds = bubbleEntity.visualBounds(relativeTo: nil)
        let extents = bounds.extents

        // 모델의 ‘두께(깊이)’ 절반 정도 + 패딩만큼 앞으로
        let frontOffset = (extents.z * 0.5) + SpaceBubbleLayoutPolicy.entityForwardPadding

        textEntity.position += SIMD3<Float>(0, 0, frontOffset)
    }
}

private extension SpaceMessageBubbleFactory {
    func isRecentMessage(_ message: Message, now: Date = .now) -> Bool {
        now.timeIntervalSince(message.createdAt) < SpaceBubbleLayoutPolicy.recentThresholdSeconds
    }

    func attachStatusLine(
        to bubbleRootEntity: Entity,
        bubbleEntity: Entity,
        isRecent: Bool
    ) {
        // 최근/일반 전환 대응
        for child in bubbleRootEntity.children where child.name == "StatusLine" {
            child.removeFromParent()
        }

        // 버블 bounds를 기준으로 라인 폭/위치 계산
        let bubbleBounds = bubbleEntity.visualBounds(relativeTo: nil)
        let bubbleExtents = bubbleBounds.extents

        let lineWidth = bubbleExtents.x * SpaceBubbleLayoutPolicy.statusLineWidthRatioToBubble
        let lineEntity = makeStatusLineEntity(isRecent: isRecent, width: lineWidth)

        let lineY = (bubbleExtents.y * 0.5) - (bubbleExtents.y * SpaceBubbleLayoutPolicy.statusLineTopInsetRatioToBubble)
        let lineZ = (bubbleExtents.z * 0.5) + SpaceBubbleLayoutPolicy.entityForwardPadding

        lineEntity.position = SIMD3<Float>(0, lineY, lineZ)
        bubbleRootEntity.addChild(lineEntity)
    }

    private func makeStatusLineEntity(isRecent: Bool, width: Float) -> ModelEntity {
        let mesh = MeshResource.generatePlane(
            width: max(width, 0.001),
            height: SpaceBubbleLayoutPolicy.statusLineHeight,
            cornerRadius: SpaceBubbleLayoutPolicy.statusLineHeight * 0.5
        )

        let tint: UIColor = isRecent ? .orange : .blue
        var material = SimpleMaterial()
        material.color = .init(tint: tint, texture: nil)
        material.roughness = .float(0.1)
        material.metallic = .float(0.0)

        let entity = ModelEntity(mesh: mesh, materials: [material])
        entity.name = "StatusLine"
        return entity
    }
}
```

</details>

### 어떤 책임을 분리했는가

- “메시지 1개를 3D 버블 엔티티로 만드는 과정” 분리
    - 3D 객체 생성 로직이 View에 섞여 SRP 위반(생성 로직 + UI 조립 혼재)

### 결과

- `SpaceMessageBubbleFactory.makeBubbleRoot(message:templateEntity:)`로 이전 생성 로직을 이동
- 텍스트 생성/중앙정렬/스케일 계산/앞쪽 배치 등의 세부 구현을 Factory에 캡슐화

### 효과

- `SpaceView`에서 “버블을 어떻게 만드는지” 세부가 사라져, 뷰가 씬 조립에 집중
- 단위 테스트 포인트가 생김
    - 예: given text → `uniformMultiplierToFitText` 결과가 제한(min/max) 내인지 등

---

## 4단계: 메시지 버블 동기화 책임 분리 (Synchronizer)

<details>
<summary> <h3> 메시지 버블 동기화 코드 </h3> </summary>

```swift
import RealityKit

@MainActor
final class SpaceMessageBubbleSynchronizer {
    private var bubbleRootByID: [MessageID: Entity] = [:]
    private let factory: SpaceMessageBubbleFactory

    init(factory: SpaceMessageBubbleFactory = .init()) {
        self.factory = factory
    }

    func sync(to root: Entity, messages: [Message], templateEntity: Entity) {
        let incomingMessageIDs = Set(messages.map(\.id))
        let existingMessageIDs = Set(bubbleRootByID.keys)

        let idSetToRemove = existingMessageIDs.subtracting(incomingMessageIDs)
        let idSetToAdd = incomingMessageIDs.subtracting(existingMessageIDs)

        // Remove 부터 진행
        for messageID in idSetToRemove {
            removeMessage(id: messageID)
        }

        // 이후 메시지 Add 진행
        for messageID in idSetToAdd {
            guard let message = messages.first(where: { $0.id == messageID }) else { continue }

            let bubbleRoot = factory.makeBubbleRoot(
                message: message,
                templateEntity: templateEntity
            )

            // 씬에 추가
            root.addChild(bubbleRoot)

            // 추적 저장
            bubbleRootByID[message.id] = bubbleRoot
        }
    }

    private func removeMessage(id: MessageID) {
        guard let entity = bubbleRootByID[id] else { return }
        entity.removeFromParent()
        bubbleRootByID[id] = nil
    }

    private func addMessage(
        message: Message,
        root: Entity,
        templateEntity: Entity
    ) {
        let bubbleRoot = factory.makeBubbleRoot(
            message: message,
            templateEntity: templateEntity
        )
        root.addChild(bubbleRoot)
        bubbleRootByID[message.id] = bubbleRoot
    }
}
```

</details>

### 어떤 책임을 분리했는가

- incoming/existing diff 계산 책임
- add/remove + 씬 상태(`bubbleRootByID`) 관리 책임

### 결과

- `SpaceMessageBubbleSynchronizer`가 `bubbleRootByID`를 보유하고, `sync(to:messages:templateEntity:)`만 노출
- `SpaceView`는 스냅샷 전달 + sync 타이밍 제어만 담당

### 효과

- View에서 “상태ful한 씬 동기화 로직”이 제거되어 가독성/응집도 개선
- 향후 최적화 포인트가 명확해짐(예: messages를 `[MessageID: Message]`로 인덱싱해서 탐색 비용 감소)

---

## 5단계: 머티리얼 세팅 분리 (Configurator)

<details>
<summary> <h3> 머테리얼 세팅 코드 </h3> </summary>

```swift

import RealityKit

struct SpaceMaterialConfigurator {
    func configureDome(domeEntity: Entity, dayPart: DayPart) {
        let gradient = DomeColor.colors(for: dayPart)

        configureShaderMaterial(on: domeEntity, surfaceName: "Dome_01", category: .resource) { material in
            try material.setParameter(name: "topColor", value: .color(gradient.top))
            try material.setParameter(name: "bottomColor", value: .color(gradient.bottom))
        }
    }

    func configureGround(
        domeEntity: Entity,
        dayPart: DayPart
    ) {
        let gradient = DomeColor.colors(for: dayPart)

        configureShaderMaterial(on: domeEntity, surfaceName: "Ground_01", category: .resource) { material in
            try material.setParameter(name: "topColor", value: .color(gradient.top))
            try material.setParameter(name: "bottomColor", value: .color(gradient.bottom))

            try material.setParameter(name: "Density", value: .float(0.6))
            try material.setParameter(name: "Contrast", value: .float(0.2))
            try material.setParameter(name: "TimeSpeed", value: .float(0.3))
        }
    }
}

private extension SpaceMaterialConfigurator {
    private func configureShaderMaterial(
        on parent: Entity,
        surfaceName: String,
        category: LogCategory = .resource,
        configure: (inout ShaderGraphMaterial) throws -> Void
    ) {
        guard let surfaceEntity = parent.findEntity(named: surfaceName) else {
            AppLog.warn(
                "Surface entity '\(surfaceName)' not found",
                category: category
            )
            return
        }

        guard
            let model = surfaceEntity.components[ModelComponent.self],
            var material = model.materials.first as? ShaderGraphMaterial
        else {
            AppLog.warn(
                "ShaderGraphMaterial not found on '\(surfaceName)'",
                category: category
            )
            return
        }

        do {
            try configure(&material)
            surfaceEntity.components[ModelComponent.self]?.materials = [material]
        } catch {
            AppLog.error(
                "Failed to configure material on '\(surfaceName)'",
                category: category,
                error: error
            )
        }
    }
}

```

</details>

### **어떤 책임을 분리했는가**

- shader surface 탐색 로직
- `ShaderGraphMaterial` 업데이트 로직

### 결과

- `SpaceMaterialConfigurator`로 이동하여 `configureDome / configureGround` API로 캡슐화
- 색상 정책은 `DomeColor.colors(for:)`를 그대로 사용
- `SpaceView`는 로드 후 configurator 호출만 수행

### 효과

- View에서 ShaderGraphMaterial 세팅 디테일이 제거되어 “읽는 흐름”이 단순해짐
- surface name 변경, 파라미터 추가/변경 같은 작업을 Configurator에서 집중 처리 가능

---

## 6단계: RealityKit **씬 상태 관리 책임 분리**

### 문제
5단계까지 진행한 뒤에도 `SpaceView`에는 아래 책임들이 남아있음

1. **Scene 상태 보유**
    - `spaceRootEntity`
    - `messageBubbleTemplateEntity`
    - `syncTask`
    - `SpaceMessageBubbleSynchronizer` 인스턴스
2. **Scene 생명주기 관리**
    - SpaceRoot 생성
    - USDZ(Dome / Message) 로드
    - Camera 엔티티 씬 추가
3. **Scene 이벤트 처리**
    - 메시지 변경 시 diff 기반 sync 트리거
    - DragGesture → 카메라 회전 로직 직접 호출


<details>
<summary> <h3> 공간 관리 컨트롤러 코드 </h3> </summary>

```swift
import RealityKit
import SwiftUI

@MainActor
final class SpaceController {
    private var domeEnvironment: DomeEnvironment
    private var rotationCamera: RotationCamera

    private var spaceRootEntity: Entity?
    private var messageBubbleTemplateEntity: Entity?
    private var syncTask: Task<Void, Never>?
    private var pendingMessages: [Message] = []

    private let bubbleSynchronizer: SpaceMessageBubbleSynchronizer
    private let materialConfigurator: SpaceMaterialConfigurator

    init(
        domeEnvironment: DomeEnvironment,
        rotationCamera: RotationCamera = .init(
            position: .init(x: 0, y: 0.7, z: 0),
            rotateSensitivity: 0.003
        )
    ) {
        self.domeEnvironment = domeEnvironment
        self.rotationCamera = rotationCamera
        self.bubbleSynchronizer = SpaceMessageBubbleSynchronizer()
        self.materialConfigurator = SpaceMaterialConfigurator()
    }

    // MARK: - Space Setup
    func configureSpace(content: RealityViewCameraContent) {
        guard spaceRootEntity == nil else { return }

        Task {
            do {
                // Camera 추가
                AppLog.debug("S1. Camera added", category: .space)
                rotationCamera.addToScene(content)

                // SpaceRoot 생성: 돔/버블 오브젝트를 한 곳에 묶는 컨테이너
                AppLog.debug("S2. SpaceRoot created", category: .space)
                let root = Entity()
                root.name = "SpaceRoot"
                content.add(root)

                spaceRootEntity = root

                // Dome 로드
                AppLog.debug("S3. Dome loaded", category: .space)
                let domeEntity = try await Entity(named: "Dome.usdz")
                domeEntity.name = "Dome"
                root.addChild(domeEntity)

                // Message template 로드
                AppLog.debug("S4. Message template loaded", category: .space)
                let messageEntity = try await Entity(named: "Message.usdz")
                messageEntity.name = "MessageBubble"
                messageBubbleTemplateEntity = messageEntity
                trySyncIfPossible()

                // 머테리얼 세팅
                AppLog.debug("S5. Materials configured", category: .space)
                materialConfigurator.configureDome(
                    domeEntity: domeEntity,
                    dayPart: domeEnvironment.dayPart
                )
                materialConfigurator.configureGround(
                    domeEntity: domeEntity,
                    dayPart: domeEnvironment.dayPart
                )
            } catch {
                AppLog.error(
                    "Failed to configure Space scene",
                    category: .space,
                    error: error
                )
            }
        }Expand commentComment on lines R38 to R85Resolved
    }
}

// MARK: - Message Sync
extension SpaceController {
    func sync(messages: [Message]) {
        AppLog.debug("SpaceController sync: \(messages.count)", category: .space)

        pendingMessages = messages
        trySyncIfPossible()
    }

    private func trySyncIfPossible() {
        guard let root = spaceRootEntity else {
            AppLog.debug("trySync blocked: root is nil", category: .space)
            return
        }
        guard let template = messageBubbleTemplateEntity else {
            AppLog.debug("trySync blocked: template is nil", category: .space)
            return
        }

        let snapshot = pendingMessages

        syncTask?.cancel()
        syncTask = Task { @MainActor in
            guard !Task.isCancelled else { return }
            bubbleSynchronizer.sync(
                to: root,
                messages: snapshot,
                templateEntity: template
            )
        }

    }
}

// MARK: - Camera Input
extension SpaceController {
    func handleDrag(_ translation: CGSize) {
        rotationCamera.handleDrag(
            translationX: Float(
                translation.width
            ),
            translationY: Float(
                translation.height
            )
        )
    }

    func endDrag() {
        rotationCamera.endDrag()
    }
}

```

</details>

### 어떤 책임을 분리했는가

- SpaceView에 남아 있던 **Scene 상태 + 생명주기 + 제어 로직**
- RealityKit 엔티티 생성/보관/동기화 책임
- MainActor 규칙을 View까지 끌고 가던 구조

### 결과

- `SpaceController`가 Scene의 **단일 진입점(Single Controller)** 이 됨
- 아래 상태들이 모두 `SpaceController`로 이동:
    - `spaceRootEntity`
    - `messageBubbleTemplateEntity`
    - `syncTask`
    - `SpaceMessageBubbleSynchronizer`
    - `RotationCamera`

```swift
@MainActor
final class SpaceController {
		private var spaceRootEntity:Entity?
		private var messageBubbleTemplateEntity:Entity?
		private var syncTask:Task<Void,Never>
		...
}
```

- Scene 구성 흐름이 하나의 메서드로 응집됨:
    
    ```swift
    spaceController.configureSpace(content:)
    ```
    
- 메시지 동기화는 명확한 API로 노출:
    
    ```swift
    spaceController.sync(messages:)
    ```
    
- 카메라 입력도 View → Controller 전달 구조로 정리:
    
    ```swift
    spaceController.handleDrag(_:)
    spaceController.endDrag()
    ```
    
---

## 결론


```swift
import SwiftUI

struct SpaceView: View {
    @EnvironmentObject private var locationProvider: LocationProvider
    @StateObject private var store: SpaceStore
    @State private var spaceController: SpaceController

    private let place: Place
    private let onNavigate: (Coordinate, Place) -> Void
        onNavigate: @escaping (Coordinate, Place) -> Void
    ) {
        _store = StateObject(wrappedValue: store)
        _spaceController = State(
            wrappedValue: SpaceController(domeEnvironment: domeEnvironment)
        )
        self.place = place
        self.onNavigate = onNavigate
    }
            RealityView { content in
                // 가상 카메라 모드 설정 (AR이 아닌 3D 공간)
                content.camera = .virtual
                spaceController.configureSpace(content: content)
            }
            .gesture(
                DragGesture()
                    .onChanged { spaceController.handleDrag($0.translation) }
                    .onEnded { _ in spaceController.endDrag()}
            )
            .ignoresSafeArea()

            await store.send(intent: .onAppear(placeID: place.id))
        }
        .onChange(of: store.state.messages.map(\.id)) {
            spaceController.sync(messages: store.state.messages)
        }
    }
}
```

### SpaceView의 최종 역할

`SpaceView`는 이제 책임만 담당 

1. **SwiftUI 화면 조립**
    - `RealityView`
    - Overlay UI (`WriteButton`)
2. **Scene 이벤트 전달**
    - View 등장 시 → `configureSpace`
    - 메시지 변경 시 → `sync(messages:)`
    - DragGesture → camera 입력 전달

```swift
RealityView { contentin
    content.camera= .virtual
    spaceController.configureSpace(content: content)
}
```

→ View 코드에서 **Entity / Task / Synchronizer가 완전히 사라짐**

### 효과

- **SRP 완성**
    - View = UI 조립 + 이벤트 전달
    - Controller = Scene 상태 + 제어
- **가독성 개선**
    - SpaceView 읽으면 바로 이해 가능
    - Scene 로직은 SpaceController 하나만 보면 됨
- **스레드 안정성 확보**
    - `@MainActor`를 Controller 경계에만 적용
    - SwiftUI ↔ RealityKit 책임 경계 명확
- **확장성**
    - 이후:
        - DayPart 변경
        - Scene 리셋
        - 메시지 애니메이션 정책 변경
    - 모두 `SpaceController` 내부 변경으로 한정 가능

