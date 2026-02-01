> 작성자: 박하연

<h1>Reality Composer Pro (RCP)</h1>
<ul>
<li>코딩 없이(또는 최소화해서) 3D 장면/인터랙션/머티리얼(Shader Graph)을 제작하고, <strong>Xcode 빌드 과정에서 Reality 파일로 컴파일</strong>해 앱에 통합하는 제작 도구</li>
</ul>
<h2>왜 RCP를 사용해야 하는가?</h2>
<ul>
<li>3D 제작 경험이 없어도 <strong>WYSIWYG</strong>로 장면 구성 가능</li>
<li><strong>타임라인/트리거 기반 상호작용</strong>, <strong>Shader Graph 머티리얼</strong>로 시각 효과 생성
<ul>
<li>색(Perceptual) 텍스처 vs 데이터(그레이스케일) 텍스처의 <strong>색공간/압축 취급이 다름</strong> → 제작 단계에서 의도에 맞게 지정해야 결과가 안정적</li>
<li>RCP에서 만든 장면/머티리얼/텍스처는 Xcode 빌드에서 컴파일·압축 파이프라인을 타며, 최종 런타임 성능에 직접 영향을 미침</li>
</ul>
</li>
<li>Xcode에서 <strong>빌드·로딩·코드 연결</strong>까지 자연스럽게 이어짐
<ul>
<li>Reality 파일을 프로젝트에 포함하면 <strong>Xcode가 “장면별 비동기 로딩 메서드”를 생성</strong>해 큰 씬도 앱 응답성을 유지하면서 로드할 수 있음</li>
</ul>
</li>
</ul>
<hr>
<h1>3D 에셋 최적화하기</h1>
<blockquote>
<p>“보이는 만큼만” 비용이 든다 → 뷰 모드(Immersive/Shared/Volume)에 따라 <strong>폴리곤/텍스처/머티리얼 전략이 달라진다!</strong></p>
</blockquote>
<ul>
<li>사용자에게 부드럽고 사실적인 경험을 보장하기 위해선 3D 에셋 최적화가 필수</li>
<li>단순히 파일 크기를 줄이는 과정을 넘어, GPU 부하를 관리하고 렌더링 시간을 단축하여 끊김 없는 상호작용을 가능하게 하는 것이 핵심</li>
</ul>
<h2>①  “어디에 보이는가” 부터 시작하자</h2>
<ul>
<li>Immersive : 콘텐츠가 전체 시야를 채우는 것
<ul>
<li>GPU 픽셀 비용이 크게 증가 → <strong>가장 공격적인 최적화 필요</strong></li>
</ul>
</li>
<li>Volume : 사용자 공간에 떠있는 것</li>
<li>Shared space : 다른 앱과 함께 표시되는 공간
<ul>
<li>다른 앱과 리소스 경쟁 → <strong>더 보수적인 예산</strong>이 안전</li>
</ul>
</li>
</ul>
<h3>폴리곤/메시 목표</h3>

애플리케이션 유형 | 폴리곤 수 권장 목표
-- | --
몰입형 장면 (Immersive Scene) | 500,000개 이하 Triangles
공유 공간 앱 (Shared Space App) | 250,000개 이하 Triangles

<p>WWDC24 가이드라인(삼각형 기준):</p>
<ul>
<li><strong>Immersive</strong>: <strong>≤ 500,000 triangles</strong> 권장</li>
<li><strong>Shared space</strong>: <strong>≤ 250,000 triangles</strong> 권장</li>
<li><strong>화면에 보이는 triangles를 ~100,000 수준</strong>으로 유지하면 헤드룸 확보에 유리</li>
<li>지형/대형 오브젝트는 <strong>청크(Chunk) 분할 → 카메라 시야에서 벗어나는 부분은 컬링(Culling = 렌더링 제외)</strong></li>
</ul>
<h2>② USD 포맷 선택 + 좌표계/단위 리스크 관리</h2>
<ul>
<li><strong>USDA (.usda) : Text</strong>
<ul>
<li>사람이 읽을 수 있는 ASCII 텍스트 형식</li>
<li>여러 사용자가 협업하여 파일을 편집하고 병합 충돌을 해결해야 하는 경우에 적합</li>
<li>Reality Composer Pro 장면 파일 포맷으로 사용됨</li>
</ul>
</li>
<li><strong>USDC (.usdc) : Binary</strong>
<ul>
<li>Binary 형식으로, 대용량 지오메트리 데이터를 효율적으로 저장하는데 최적화</li>
</ul>
</li>
<li><strong>USDZ (.usdz) : Package</strong>
<ul>
<li>텍스쳐 같은 모든 종속 파일을 하나의 패키지로 압축한 형식</li>
<li>최종 에셋을 배포하고 공유하는데 적합</li>
</ul>
</li>
</ul>
<p><strong>좌표계/단위 주의:</strong></p>
<ul>
<li>RealityKit 좌표계: <strong>Z forward / Y up / +X right</strong>, 단위는 <strong>meters</strong></li>
<li>DCC(예: Blender)와 Up axis/Forward axis가 달라 <strong>import 시 회전·스케일 문제</strong>가 흔함 → “초기 테스트”가 비용 절감 포인트</li>
</ul>
<h2>③ 텍스처 메모리 최적화 (가장 중요!)</h2>
<h3>1. Texture Packing (텍스쳐 패킹)</h3>
<ul>
<li>거칠기(<code>Roughness</code>), 메탈릭(<code>Metallic</code>), 앰비언트 오클루젼(<code>Ambient Occlusion</code>) 등 흑백 음영 텍스쳐(<code>Grayscale Texture</code>)를 사용하는 것들은 <strong>각각 별도 파일로 존재할 경우 압축이 되지 않음 → 메모리 비효율적으로 사용</strong></li>
<li><strong>Texture Packing은 여러 <code>Grayscale Texture</code>를 하나의 <code>RGB Texture</code> 파일의 각 채널(R, G, B)에 결합(Packing)하는 기법</strong></li>
<li><code>RGB Texture</code>는 앱 빌드 시 압축이 가능해져 <strong>패킹만으로 PBR 에셋 텍스처 크기를 “최대 40%까지” 줄일 수 있음</strong></li>
<li>또한, Reality Composer Pro 셰이더 그래프에서 <code>Separate 3</code> 노드를 사용하여 패킹된 텍스쳐 각 채널을 다시 분리한 후, 해당 머테리얼 속성에 연결 가능</li>
</ul>
<h3>2. Handling Normal Maps (노멀 맵 처리)</h3>
<ul>
<li>노멀 맵은 표면의 미세한 굴곡을 표현하여 적은 폴리곤으로 높은 디테일을 구현하는 핵심 텍스쳐 → 하지만 잘못 처리하면 렌더링 오류가 발생하기 쉬움</li>
<li>형식 : RealityKit 은 OpenGL 형식 노멀맵 사용.
<ul>
<li>DirectX 형식 노멀맵을 사용하는 경우, DirectX 형식은 OpenGL과 비교하여 녹색 채널이 반전되어 있어 호환되지 않음</li>
<li>따라서 DCC 툴에서 내보낼 때 형식을 올바르게 설정하는 것이 매우 중요!</li>
</ul>
</li>
<li>데이터 범위 : 노멀 맵 텍스쳐 파일은 픽셀 값을 [0, 1] 범위로 저장 → 셰이더는 이를 [-1, 1] 범위 벡터로 해석해야 함
<ul>
<li>Reality Composer Pro 셰이더 그래프에 내장된 <code>Normal Map Decode</code> 노드를 이용해서 변환하면 정확하게 수행할 수 있음</li>
</ul>
</li>
</ul>
<hr>
<h2>④ 머티리얼/셰이딩 최적화 (성능-퀄리티 교환 설계)</h2>
<ol>
<li><strong>Unlit + 베이킹</strong>을 최대한 활용</li>
<li>부족하면 <strong>EnvironmentRadiance 등으로 “반사만” 선택적으로 추가</strong></li>
<li>투명 머티리얼은 최소화(오버드로우 비용)</li>
</ol>
<h3>1. 머티리얼 인스턴싱 (Material Instancing)</h3>
<ul>
<li>장면 내에 동일한 구조를 가지지만 텍스처만 다른 여러 머티리얼이 필요할 경우, <strong>머티리얼 인스턴스</strong>를 사용하는 것이 매우 효율적</li>
<li>Reality Composer Pro에서 마스터 머티리얼을 생성한 후, 텍스처 파일 참조와 같은 특정 속성을 '입력으로 승격'
<ul>
<li>이후 '인스턴스 생성' 기능을 사용하면, 마스터 머티리얼의 복잡한 셰이더 그래프 로직은 그대로 재사용하면서 텍스처만 다른 여러 개의 파생 머티리얼을 손쉽게 만들 수 있음</li>
</ul>
</li>
<li>이 방식은 개발 시간을 단축시킬 뿐만 아니라, 렌더링 엔진이 동일한 셰이더 코드를 중복으로 로드하지 않아도 되므로 앱의 전반적인 성능 향상에도 기여</li>
</ul>
<h3>2. 라이팅 베이킹 (Lighting Baking)</h3>
<ul>
<li>동적 조명(Dynamic Lighting)은 실시간으로 그림자와 하이라이트를 계산하기 때문에 성능 비용이 매우 높음</li>
<li>특히 정적인 환경에서는 <strong>라이팅 베이킹(Lighting Baking)</strong> 기법을 사용하는 것이 효과적
<ul>
<li>Blender와 같은 외부 DCC 툴에서 조명, 그림자, 앰비언트 오클루전 등 모든 셰이딩 정보를 미리 계산하여 객체당 단일 텍스처로 '굽는' 방식</li>
<li>이렇게 생성된 텍스처를 RealityKit의 <strong>'조명 없음(Unlit)'</strong> 머티리얼과 함께 사용하면, 동적 조명 계산에 드는 비용 없이도 매우 사실적인 조명 효과를 구현할 수 있어 성능 최적화에 매우 유리</li>
</ul>
</li>
</ul>
<h3>3. 투명도 관리 (Managing Transparency)</h3>
<ul>
<li>투명(Transparent) 머티리얼은 GPU에 상당한 부담을 줌
<ul>
<li>동일한 픽셀을 여러 번 겹쳐 그려야 하는 <strong>오버드로우(Overdraw)</strong> 현상을 유발하기 때문</li>
<li>특히 여러 겹의 투명 레이어가 쌓일 경우 성능 저하가 심각해질 수 있음</li>
</ul>
</li>
<li>예를 들어, 잔디나 나뭇잎 같은 요소를 구현할 때, 단순히 투명 텍스처가 적용된 사각형 카드(Card)를 여러 개 겹치는 방식은 피하자 → 대신, 풀잎 모양의 <strong>실제 지오메트리</strong>를 사용하는 것
<ul>
<li>폴리곤 수가 다소 늘어나더라도 오버드로우를 줄여 최종적으로 더 나은 성능을 보이는 경우가 많음</li>
</ul>
</li>
</ul>
<hr>
<h2>⑤ 환경 및 조명 최적화</h2>
<ul>
<li>몰입형 환경에서 사용자 시야를 채우는 배경(Skydome)과 PBR 머티리얼에 사실적인 조명과 반사를 제공하는 이미지 기반 조명(IBL)을 효율적으로 관리해야 함</li>
</ul>

특성 | 스카이돔 (Skydome) | 이미지 기반 조명 (IBL)
-- | -- | --
목적 | 사용자의 시야에서 장면 가장자리 너머의 배경을 시각적으로 채움 | PBR 머티리얼에 사실적인 조명과 반사를 제공
머티리얼 | 조명 없음(Unlit) 머티리얼 사용 강력히 권장 | Image Based Light 컴포넌트를 통해 PBR 머티리얼에 영향을 줌
텍스처 해상도 | 화면의 많은 부분을 차지하므로 최소 8K 이상의 고해상도 권장 | 반사가 심한 표면이 없다면 512px 정도의 저해상도로도 충분
텍스처 형식 | 일반 LDR 이미지 (예: PNG, JPG) | HDR (High Dynamic Range), 위도/경도(Lat/Long) 형식


<ul>
<li><strong>Skybox(배경)는 크게</strong>, <strong>IBL 텍스처는 작게</strong>
<ul>
<li>배경은 화면을 많이 차지하지만, IBL은 조명/반사 계산용으로 “필요 이상 고해상도”가 체감이 낮음</li>
</ul>
</li>
</ul>
<hr>
<h2>성능 측정(Profiling) 도구</h2>
<ul>
<li>
<p>최적화는 일회성 작업이 아닌 지속적인 과정</p>
</li>
<li>
<p><strong>Reality Composer Pro</strong> <strong>Statistics</strong> 패널을 통한 실시간 확인</p>
</li>
<li>
<p><strong>Instruments의 RealityKit Trace</strong> 사용</p>
</li>
</ul>
<h1>참고 자료</h1>
<ul>
<li><a href="https://developer.apple.com/videos/play/wwdc2023/10273/?utm_source=chatgpt.com">https://developer.apple.com/videos/play/wwdc2023/10273/?utm_source=chatgpt.com</a></li>
<li><a href="https://developer.apple.com/videos/play/wwdc2024/10186/">https://developer.apple.com/videos/play/wwdc2024/10186/</a></li>
</ul>
<!-- notionvc: 7c2e4c93-127f-4f0b-88b7-e345da872817 -->