---
title: "It Takes Two 모작"
subtitle: "2인 협동 어드벤처 · Unity"
engine: "Unity / C#"
period: "2022.08"
team: "개발자 2인"
status: "Highlights"
image: "/images/ittakestwo-1.webp"
video: "https://youtu.be/23g39-UNHLQ"
tags: ["Unity", "FSM", "Shader", "Bezier", "IK"]
links: { git: "https://github.com/LimHyun-ji/ItTakesTwo_GG", doc: "https://www.miricanvas.com/v/11j6dmn", video: "https://youtu.be/23g39-UNHLQ" }
---
## 프로젝트 소개
 Steam 게임 It Takes Two의 SnowGlobe 챕터의 일부를 모작한 프로젝트입니다. 일반적인 RPG 게임에는 드문 <strong>오브젝트와의 특수 상호작용</strong>을 최대한 비슷하게 구현하도록 노력하였으며 2인 협동 플레이 콘텐츠라는 점을 고려한 <strong>시각적 요소</strong> 또한 구현하였습니다. 또한, <strong>코드의 재사용성 및 확장성</strong>을 고려하여 구조적으로 설계하였습니다.
## 📚프로젝트 자료
↘️클릭 시 원본 링크로 이동합니다
### [코드 분석 및 기술소개서 ](https://www.miricanvas.com/v/11j6dmn) 
### [깃허브 Repository](https://github.com/LimHyun-ji/ItTakesTwo_GG)
## 💻담당 업무 및 해당 업무에서 사용된 기술
- 클래스 기반의 상태머신 설계를 통한 캐릭터의 상태 제어
  <strong>캐릭터 상태 머신 다이어그램</strong>
  ![](/images/side/ittakestwo/img1.png)
- 열거형 기반의 카메라 상태머신 설계를 통한 카메라 상태 제어
  <strong>카메라 상태머신 다이어그램</strong>
  ![](/images/side/ittakestwo/img2.png)
  - 카메라와 플레이어 사이의 장애물 감지 및 거리 조정 기능 포함
- <strong>벡터의 내적을 이용한 Sliding 구현 </strong>
  - 어느 경사면에서나 확장성 있게 적용하기 위해 게임 수학 활용
  - 입력 Vector와의 일치 여부 또한 판별하여 가감속 가능
- <strong>Bezier곡선을 이용한 캐릭터 RollerCoaster 기능 구현 및 곡선 Editing 기능</strong>
  - Unity Editor GUI를 통해 곡선 편집 가능
  - 수학적 Bezier곡선 공식을 코드화
- <strong>다이얼로그 시스템 - XML을 이용하여 로드</strong>
  - 대사가 바뀌어도 유동적으로 xml문서에서 편집 가능
- <strong>Shader를 이용한 타 플레이어의 위치 파악</strong>
  - Silhouette 쉐이더를 이용해 타 플레이어 위치 표시
  - 본인은 적용하지 않기 위해 Dummy Object 와 ray 활용
- <strong>IK를 이용하여 애니메이션 구현</strong>
  - 자석의 움직임을 손이 따르도록 구현
## 📝프로젝트를 진행하며 배운 점📝
<div class="callout"><span class="ci">💡</span> <strong>게임 수학에 대한 이해</strong><br><br>플레이어의 슬라이딩 시스템은 특정한 경사면뿐 아니라 어디에서나 확장성 있게 적용되도록 벡터의 내적을 활용해 구현했습니다. 플레이어의 Normal 벡터와 수직벡터를 통해 땅의 경사면 벡터를 구하고, 플레이어를 해당 방향으로 미끄러지도록 했습니다. 슬라이딩 도중에는 입력 벡터와 경사면 벡터의 내적값을 구해 기준치보다 작으면 감속, 크면 가속하도록 해 플레이어의 입력에 자연스럽게 반응합니다.<strong><br></strong></div>
<div class="callout"><span class="ci">💡</span> <strong>Shader 및 시각적 요소를 고려한 기능 개발<br><br></strong>2인 협동 플레이의 특성상 타 플레이어의 위치를 파악하는 것이 중요했습니다. 카메라의 Depth와 ViewPort로 화면을 2분할해 타 플레이어의 행동을 한 화면에서 보여주었지만, 이것만으로는 어디에 있는지 직관적으로 알기 어려워 쉐이더로 실루엣도 보여주었습니다. 실루엣은 Stencil Buffer와 Z pass로 구현했고, 본인에게는 적용되지 않도록 Dummy 오브젝트에 Ray를 쏘아 적용 대상인지 판별했습니다. 추가로 눈밭에 궤적을 남기는 Compute Shader를 적용했습니다. 쉐이더를 적절히 사용하면 프로젝트의 시각적 퀄리티를 높일 수 있다는 것을 알게 됐고, 그래픽스와 컴퓨트 쉐이더를 공부하며 적절한 예제를 찾아 프로젝트에 적용했습니다.</div>
