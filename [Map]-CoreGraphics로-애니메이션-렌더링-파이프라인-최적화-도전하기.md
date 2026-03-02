> 작성자: 제민우  
> 관련 PR: https://github.com/boostcampwm2025/ios04-ChanaPing/pull/379 


# 1. 배경

> [지도 마커가 이미지만 지원한다고? 그럼 애니메이션은?!](https://github.com/boostcampwm2025/ios04-ChanaPing/wiki/%5BMap%5D-지도-마커가-이미지만-지원한다고%3F-그럼-애니메이션은%3F!)

PoC 과정(위 문서 참고)에서 NaverMap SDK의 마커 오버레이는 비트맵 이미지만 지원하여 **동적 UI 렌더링이 불가능하다는 문제**에 마주쳤습니다.   
이를 해결하기 위해 1/60초마다 SwiftUI View에 offset을 적용하고 `ImageRenderer`로 이미지를 생성해 마커에 할당하여 애니메이션 효과를 만들어냈습니다.

그러나 마커 개수가 증가하면서 **애니메이션이 끊기고** **앱이 반응하지 않는 문제**가 발생했습니다.
또한 **일부 마커가 렌더링되지 않는 문제**가 확인되었습니다 (하단 30개, 100개 영상 참고).

|10개 - 일반 환경|30개 - 고부하 환경 |100개 - 극단적인 환경|  
|---|---|---|  
|<img width=100% src="https://github.com/user-attachments/assets/3570e6be-7a40-4d91-9663-10a13281cdf7"> |<img width=100% src="https://github.com/user-attachments/assets/89c471f1-184b-4a35-abb1-fe8965d6c27d"> |<img width=100% src="https://github.com/user-attachments/assets/f1f4c3ee-dfb9-423e-a31e-7265859f6e9c"> |


장기 사용자의 경우 특정 반경 내 메시지가 누적되어 앱 사용성에 치명적인 영향을 미칠 수 있는 이슈였습니다.
따라서 문제의 원인을 명확히 정의하기 위해 프로파일링을 진행했습니다.

# 2. 프로파일링

> **프로파일링 환경**
> 
> - iPhone 14, iOS 26.2
> - 애니메이션 마커 10개, 30개, 100개 별로 프로파일링 진행.
>     - 마커당 메시지 수 5개
>     - 장소 태그있는 메시지 : 장소 태그없는 메시지 = 1 : 1

|||  
|---|---| 
|전체|<img width=100% src="https://github.com/user-attachments/assets/b15ab6aa-21b8-474d-9b68-3f1b6ee9898f">|  
|Hang 발생 구간|<img width=100% src="https://github.com/user-attachments/assets/3d13dccc-112e-4c3a-a29b-3b8c1863a8fd">|  


프로파일링 결과에서 다음 두 가지 현상을 확인할 수 있었습니다.
- Hang / Hitch 발생
- SwiftUI Long Updates 발생

## 원인 분석
스레드별 사용률을 보면 작업이 메인 스레드에 집중되어 있음을 확인할 수 있습니다. 메인 스레드 과부하가 Hang/Hitch의 직접적인 원인인 만큼, 메인 스레드에서 어떤 작업이 실행되고 있는지 추적했습니다.

주목할 점은 **Hang이 발생한 구간과 SwiftUI Long Update 구간이 정확히 일치**한다는 점이었습니다. 따라서 SwiftUI Update가 메인 스레드 부하에 큰 영향을 주고 있다고 판단했습니다.  

### (1) 매 프레임 전체 View를 다시 렌더링
현재 구조는 1/60초마다 SwiftUI View에 offset을 적용하고 `ImageRenderer`로 이미지를 생성합니다. 이때 매 프레임마다 다음 파이프라인이 실행됩니다.
```
1. SwiftUI View 레이아웃 계산
2. View Hierarchy 순회
3. CoreGraphics 컨텍스트 생성
4. 픽셀 데이터 렌더링
5. UIImage 객체 생성
```
마커가 N개라면 이 과정이 초당 `N x 60`회 반복됩니다.  
마커 30개 기준으로 초당 1,800회, 100개 기준으로 초당 6,000회입니다.


### (2) 메인 스레드의 과부화
`SwiftUI View Updates`는 메인 스레드에서 실행됩니다. 따라서 (1)의 렌더링 작업이 메인 스레드 부하로 이어집니다.  

Hang 발생 구간의 Call Tree를 보면 `BubbleImageRender.render()`가 전체 메인 스레드 사용 시간의 **82.5%** 를 차지하고 있습니다. 즉, 메인 스레드의 작업 중 렌더링 작업이 큰 비중을 차지하고 있습니다.


## 결론
**병목 원인: 매 프레임마다 전체 View 렌더링이 메인 스레드를 대부분 점유하는 구조**

해결 방향은 두 가지입니다.

- 렌더링 비용 자체를 줄이기 — 변경된 부분만 다시 그리기
- 렌더링 작업을 백그라운드 스레드로 이동
  - 해당 방식을 선택하지 않은 이유는 하단의 `추가 개선 가능성` 단락에 작성해두었습니다.

# 3. 목표

Hitch (애니메이션이 끊김), Hang(앱이 반응하지 않음), 마커 사라짐(렌더링 과부하로 추측)을 해결해야 했습니다. 

애니메이션 갱신 주기는 60fps가 이상적이지만, 마커가 많은 환경에서는 과도한 부하를 일으켰습니다. 현실적인 제약으로 인해 30fps로 낮출 계획이었으나, 그 전에 **렌더링 병목이라는 근본적인 문제를 해결**하고자 했습니다.

최적화를 위해 구체적인 목표를 정의했습니다.

- **목표 환경**: 30개 마커 환경에서 30fps 렌더링 시 안정적인 성능을 확보
    - 지도 화면에 동시 표시 가능한 메시지 크기를 고려했을 때, 30개를 고부하 환경의 기준으로 설정
- **성능 측정 기준**: 100개 마커 환경, 60fps 렌더링
    - 극단적인 조건에서 측정해 성능 병목 지점을 명확히 드러내기 위해

# 4. 시도한 방법

## 1) CoreGraphics를 이용한 이미지 렌더링

첫 번째로 렌더링 파이프라인 간소화, SwiftUI Long Updates를 해결하고자 **CoreGraphics로 메시지 컴포넌트를 직접 그려 합성**하는 방식을 시도했습니다.

`UIGraphicsImageRenderer`는 비트맵 컨텍스트에 직접 그리기 때문에 SwiftUI의 레이아웃 계산과 hierarchy 순회 과정을 생략할 수 있습니다.

따라서 `레이아웃 엔진 돌리기 + View 렌더링` 과정이 생략되고, `픽셀 버퍼에 그리는 과정`만 남게 됩니다. 이를 통해 렌더링 과정을 간소화 할 수 있고, SwiftUI Long Updates 문제도 해결할 수 있을 것이라 생각했습니다.

### 결과

<img width=100% alt="cg만" src="https://github.com/user-attachments/assets/e243d1db-3b80-4983-b2c2-1fcab6381161" />

`SwiftUI Long Updates`와 `Hitch`가 제거되었지만, `Hang`은 여전히 남아있었습니다.  
실행 환경에서 애니메이션 또한 동작하지 않았습니다.

렌더링 과정을 간소화하는 것으로는 부족하였고, 추가적인 방안을 고려해야했습니다.

## 2) 바뀐 부분만 다시 그리기 + 캐싱

CoreGraphics 렌더링 과정에서 최적화 할 방법을 고민하던 중 **SwiftUI의 diff 렌더링 방식**에서 힌트를 얻을 수 있었습니다. 

![ScreenRecording_02-06-2026_08-36-16_1](https://github.com/user-attachments/assets/18a9ee84-b77b-4a32-92db-7142042f4ce1)

메시지 마커에서 애니메이션이 필요한 부분은 **컨텐츠, 작성일 영역**이므로 해당 부분만 새로 그리고, 이외 영역은 캐싱하는 방식을 떠올렸습니다. 이후 캐싱된 배경과 새로 렌더링한 컨텐츠를 합성해 최종 이미지를 생성합니다.

이를 위해 마커를 다음과 같은 레이어로 구성했습니다.

| 레이어 | 내용 | 생성 시점 | 캐시 |
| --- | --- | --- | --- |
| **1. 공용 베이스** | 테두리, 배경, chevron, 외곽선, 아이콘 | 첫 사용 시 1회 | 전역 2장 (장소태그 유무) |
| **2. 장소 텍스트** | 장소명 등 고정 텍스트 | 마커/장소별 최초 1회 | placeId 또는 장소명 기준 |
| **3. 애니메이션** | 컨텐츠 텍스트, 작성 시간 | 매 프레임 또는 progress 변경 시 | (선택) progress 구간별 캐시 |

### 결과
<img width=100% alt="캐싱까지" src="https://github.com/user-attachments/assets/ec5cd51a-8705-4e0b-8e93-030fd2b8ffe2" />

그 결과 Hang이 모두 사라지게 되었습니다.

#### CPU 사용

|||  
|---|---|  
|diff + 캐싱 전|<img width=100% src="https://github.com/user-attachments/assets/e7c651bc-e3aa-4521-a448-a3a8f5890561" />|  
|diff + 캐싱 후|<img width=100% src="https://github.com/user-attachments/assets/a5d120b6-5336-4a79-a28c-cf88e4904f5a" />|

또한 CoreGraphics만 적용했을 때와 비교하여, 캐시 히트 시 렌더링을 생략하면서 CPU 사용이 매 프레임 연속적인 패턴에서 간헐적인 패턴으로 개선되었습니다.

# 5. 최종 결과

최종적으로 아래와 같은 개선이 이루어졌습니다.  

> 마커 100개, 애니메이션 3사이클(약 10초) 기준으로 측정한 결과입니다.  
> 

|||  
|---|---|  
|초기|<img width=100% alt="최종-전" src="https://github.com/user-attachments/assets/90e6aff4-acf1-4b2a-80c1-39c6743e6626" /> |  
|최종|<img width=100% alt="최종-후" src="https://github.com/user-attachments/assets/205f999f-a1e9-440e-9c55-956c28572a68" />|

| 지표 |개선 전|개선 후 |  
|---|---|---|  
| **Hang 횟수**| 6 | 0 |  
| **Hang 평균 지속 시간**  | 1.00 s | 0 s |  
| **Hitch Ratio**  | 81.6 ms/s | 0 ms/s |  
| **마커 누락 문제** | 발생 | 미발생 |  

개선 후 Hitch와 Hang이 모두 제거되었습니다. 또한 기존에 렌더링 과부하로 인해 일부 마커가 화면에 표시되지 않던 문제도 함께 해결할 수 있었습니다.

### 실행 영상
> 실제 실행 영상은 30fps 기준입니다.

|개선 전|개선 후|  
|---|---|  
|<img width=60% src="https://github.com/user-attachments/assets/5da895ac-5291-4881-b394-e615c67c4562">|<img width=100% src="https://github.com/user-attachments/assets/c4132382-238f-45a9-bd03-bde8f4bcd0d7">|


# 추가 개선 가능성

### (1) CoreGraphics 렌더링 과정을 백그라운드 스레드에서 실행

초기 프로파일링에서 메인 스레드 과부하가 주요 원인임을 확인했습니다.

렌더링을 백그라운드 스레드로 옮기기 위해 `Task.detached`를 시도했으나, 다음과 같은 문제가 있었습니

```swift
MapViewController (60fps Timer)
  └→ MessageMarkerManager.updateAnimations()          [@MainActor]
       └→ tickAnimation(for:currentTime:)              [@MainActor]
            └→ renderScheduler.scheduleAnimationRender() [@MainActor]
                 └→ Task { @MainActor in               ← Task 1 생성
                      └→ await renderer.renderRotatingBubble()
                           └→ Task.detached {          ← Task 2 생성 (MainActor 탈출용)
                                ├→ await cache.baseImage()       ← actor hop
                                ├→ await cache.setBaseImage()    ← actor hop
                                ├→ await cache.locationTextImage() ← actor hop
                                ├→ await cache.setLocationTextImage() ← actor hop
                                └→ CG 렌더링 (compositor)
                              }.value
                      └→ marker.setIcon(image)         ← MainActor로 복귀
                    }

```

- 마커 N개 × 60fps = 매 프레임마다 N×2개 Task 생성
    - `scheduleAnimationRender`에서 `Task { @MainActor in }` 생성
    - `renderRotatingBubble` 내부에서 `Task.detached` 생성
- 캐시가 `actor`로 격리되어 있어 detached task 내에서 actor hop 4번 발생
- **예시:** 마커 10개 애니메이션 시 초당 1,200개 Task 생성 + 2,400번 actor hop

이를 해결하려면 애니메이션 트리거부터 렌더링까지의 전체 아키텍처를 재설계해야 했습니다. 그러나 다음 이유로 이번 작업에서는 적용하지 않았습니다:

- 애니메이션 스케줄링 구조 전면 변경 필요
- 기존 캐싱 메커니즘과의 호환성 문제
- MainActor 격리 해제 시 UI 업데이트 동기화 이슈
- 프로젝트 일정 대비 리스크가 큰 구조적 변경

### (2) GPU 사용

조사 결과, Metal을 활용하면 현재 CPU가 수행하는 이미지 합성과 변환 작업을 GPU로 오프로드할 수 있음을 확인했습니다.

Metal은 병렬 처리에 특화되어 있어 여러 마커의 이미지를 동시에 처리할 수 있지만, 다음과 같은 이유로 현 시점에서는 도입하지 않았습니다:

- Metal Shading Language 학습 비용
- Metal 렌더링 파이프라인 구축 필요
- CoreGraphics → Metal 전환 시 렌더링 로직 전면 재작성

따라서 점진적 개선을 목표로, 우선 CPU 렌더링 최적화에 집중하고 Metal 도입은 추후 검토하기로 했습니다.
