> 작성자: 제민우  
> 관련 PR: https://github.com/boostcampwm2025/ios04-ChanaPing/pull/175



# ARView와 RealityKit의 구조
<img width=40% alt="image" src="https://github.com/user-attachments/assets/b25a3b6b-ad72-41bc-9af5-23557850908f" />


ARView 인스턴스를 통해 렌더링된 3D 그래픽을 사용자에게 표시할 수 있음.
UIView를 상속받기 때문에 뷰 계층 구조에 추가 가능.

- ARView는 하나의 Scene 인스턴스를 가짐.
- 기능: 렌더링 옵션, 카메라모드, 사용자 상호작용 처리, 뷰의 특정 위치에 있는 엔티티 찾기

**Scene**

ARView가 렌더링하는 엔티티 컬렉션을 보유하는 **컨테이너**

`AnchorEntity`만 직접 가질 수 있고, 일반 엔티티는 반드시 Anchor 하위에 존재해야 함.

**Entity**

- Scene에 존재할 수 있는 모든 객체의 최소 단위.
- 보이는 모델, 소리, 충돌 영역, 카메라 등 모두 포함.
- 엔티티는 다양한 `Component`로 구성됨.

**Component**
|||  
|---|---|  
|Entity와의 관계|<img width=60% alt="image" src="https://github.com/user-attachments/assets/a0b4a7a9-da2d-4388-8b1e-84f995d5d5fc" />|  
|예시|<img width=60% alt="image" src="https://github.com/user-attachments/assets/18592f6e-fa1e-4a38-941c-6e71c46e4398" />|

- 개별 엔티티에 추가될 수 있는 특정 행동과 데이터를 정의.
- 필요한 컴포넌트를 조합해 엔티티를 구성함.


# RealityView란?  
`RealityView`는 RealityKit 컨텐츠(엔티티)를 나타내는 SwiftUI 뷰.  
초기에는 visionOS에서 2D 컨텐츠(SwiftUI)와 3D 컨텐츠(RealityKit)의 통합을 위해 만들어졌지만,
WWDC24 이후 `RealityView`를 iOS에서도 사용가능.

<img width=60% alt="image" src="https://github.com/user-attachments/assets/98808ba5-221a-49c1-aea0-6494aabf77af" />


- RealityView의 `Content`는 Entity 컬렉션 컨테이너로 ARView의 `Scene`과 대응.
- ARView의 Scene은 `AnchorEntity`만 가질 수 있지만, RealityView의 `Content`는 일반 `Entity`도 직접 추가 가능.

### **🤔 ARView가 아닌 RealityView를 선택한 이유**

현재 프로젝트는 **SwiftUI 기반** 프로젝트

- ARView는 UIKit 기반이므로 `UIViewRepresentable`로 래핑 필요
- SwiftUI 모디파이어 사용 가능 (`DragGesture` 등).
- `AnchorEntity`를 꼭 사용하지 않아도 됨.
    - `Anchor`는 AR 환경에서 가상 객체를 현실 세계의 특정 위치에 고정하기 위해 사용.
    - 현재는 non-AR 환경이라 Anchor를 사용할 필요가 없음.
    - 따라서 불필요한 계층 구조를 없애기 위해 `AnchorEntity` 사용 안함.

# 참고 자료
- [WWDC23 ARKit 앱을 공간 경험에 맞게 개선하기](https://developer.apple.com/kr/videos/play/wwdc2023/10091/)
- [ARView](https://developer.apple.com/documentation/realitykit/arview)
- [RealityView](https://developer.apple.com/documentation/RealityKit/RealityView)
- [Displaying 3D objects with RealityView on iOS, iPadOS and macOS](https://www.createwithswift.com/displaying-3d-objects-with-realityview-on-ios-ipados-and-macos/)
- [RealityView Attachments on iOS 18 & Visually Appealing AR Labeling Alternatives](https://stackoverflow.com/questions/79143202/realityview-attachments-on-ios-18-visually-appealing-ar-labeling-alternatives)