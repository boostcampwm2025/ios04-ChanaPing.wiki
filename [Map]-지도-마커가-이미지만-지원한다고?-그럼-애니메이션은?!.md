> 작성자: 제민우  
> 관련 PR: [PoC](https://github.com/boostcampwm2025/ios04-ChanaPing/pull/10), [구조 개선](https://github.com/boostcampwm2025/ios04-ChanaPing/pull/210)
# 배경

https://github.com/user-attachments/assets/344d07d4-b896-4318-9fef-361bf915863d


지도 화면에서 동일한 위치에 여러 기록이 쌓였을 때, 가장 쉬운 방법은 "3개"라는 숫자 배지를 표시하는 것입니다.  
하지만 우리 서비스의 핵심 가치 중 하나는 `위치에 남겨진 이야기를 발견하는 경험`이기에,
단순한 개수보다 "어떤 메시지들이 있는지"를 먼저 보여주고 싶었습니다.

이를 위해 위 영상처럼 메시지들을 회전 애니메이션으로 순차 노출하는 방식을 기획했고, 사용자는 지도 화면을 탐색하며 각 장소에 남겨진 기록을 미리 확인할 수 있도록 했습니다.

# 문제점
> https://navermaps.github.io/ios-map-sdk/guide-ko/5-2.html  

하지만 Naver Map SDK의 마커 오버레이(`NMFMarker`)는 비트맵 이미지(`NMFOverlayImage`)만 지원한다는 문제가 있었습니다.  
따라서 애니메이션처럼 동적인 UI 렌더링이 불가능했습니다.

# 고민 과정
이 문제를 해결하기 위해 **"애니메이션은 어떻게 동작하는가?"** 라는 근본적인 질문부터 출발했습니다.  

애니메이션이나 동영상은 결국 **정적인 이미지들의 연속**입니다.  
각 프레임을 빠르게 전환하면 사람의 눈은 이를 연속적인 움직임으로 인식합니다.  
이것이 바로 **"[persistence of vision(잔상 효과)](https://en.wikipedia.org/wiki/Persistence_of_vision)"** 원리이며, 영화가 초당 24 프레임으로 동작하는 이유입니다.

그렇다면 네이버 지도 SDK의 제약사항을 다시 보면
- ❌ 애니메이션(또는 View) API가 없다.
- ✅ 하지만 마커의 이미지를 빠르게 교체하는 것은 가능하다!  

이에 따라 **"정적 이미지만 지원하는 환경에서, 이미지를 빠르게 교체해 애니메이션을 만들 수 있지 않을까?"** 라는 아이디어를 떠올리게 되었습니다.

# 해결책
위 접근 방식에 따라 다음과 같은 파이프라인을 설계했습니다.  

1. **SwiftUI 뷰 + offset 적용**
2. **각 프레임마다 정적 이미지로 캡처**
  - `SwiftUI`의 **`ImageRenderer`** 를 이용해 애니메이션의 특정 시점을 `UIImage`로 변환
  - 즉, 한 사이클을 여러 개의 스틸컷으로 분해
3. **타이머 기반 이미지 교체**
  - 캡처한 이미지들을 순서대로 마커의 `iconImage` 속성에 설정

일반적인 iOS 디바이스의 주사율은 60fps이므로, 1초간 최대 60개의 이미지를 교체한다면 일반적인 애니메이션과 동일한 부드러운 움직임을 재현할 수 있을 것이라 판단했습니다.  

# 한계점
> 초기 PoC 과정의 프로파일링 결과입니다.  

마커를 100개 설정 시 아래 영상과 같이 프레임 드랍이 발생했습니다.  

https://github.com/user-attachments/assets/3d996011-a5c2-4847-b668-9c854b803a13

|Type|Result|  
|---|---|  
|CPU|<img width=60% src="https://github.com/user-attachments/assets/53a46a2d-8f13-41ff-8aff-73e8ca1e35f7">|  
|Memory|<img width=60% alt="스크린샷 2025-12-18 오전 4 44 46" src="https://github.com/user-attachments/assets/e7cfcca9-0b3b-497b-aa90-ae42cb25e269" />  |  
|Energy Impact|<img width=60% alt="스크린샷 2025-12-18 오전 4 44 42" src="https://github.com/user-attachments/assets/e0ea328f-812b-4a2e-923a-0acbcf4ba034" /> |


- 애니메이션 트리거 시 CPU 사용량이 매우 높게 튑니다.
- 메모리 사용량 및 에너지 사용량 또한 매우 큰 상황입니다.  


**Note**
> [!Note]
> - 화면에 보이지 않는 버블도 메모리에 올라가 있는 상황입니다.
>    - 타이머 트리거에 따라 애니메이션 계산 로직 등이 수행되어 CPU 사용량이 높은 것으로 판단됩니다.
>    - 실제 구현 시에는 사용자가 지도 움직임을 멈추면 화면에 보이는 영역에 대한 버블만 fetch 한다면, 성능 개선이 가능할 것 같습니다.
> - 현재 겹치는 버블이 많아, 클러스터링 적용 후 재측정이 필요합니다.
> - 위 방법 적용 후에도 최적화가 필요하다면, `ImageRender` 대신 `CoreGraphics`를 이용해 직접 그리는 방식을 고려중입니다.

## 개선
- [CoreGraphics로 애니메이션 렌더링 파이프라인 최적화 도전하기](https://github.com/boostcampwm2025/ios04-ChanaPing/wiki/%5BMap%5D-CoreGraphics%EB%A1%9C-%EC%95%A0%EB%8B%88%EB%A9%94%EC%9D%B4%EC%85%98-%EB%A0%8C%EB%8D%94%EB%A7%81-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EC%B5%9C%EC%A0%81%ED%99%94-%EB%8F%84%EC%A0%84%ED%95%98%EA%B8%B0)