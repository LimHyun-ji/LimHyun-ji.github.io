---
title: "Cinepx"
subtitle: "메타버스 영화 촬영 플랫폼 · Unity"
engine: "Unity / C#"
period: "2022.10 – 2022.11"
team: "XR 2 · AI 2 · CR 1"
status: "Highlights"
image: "/images/cinepx-1.webp"
video: "https://youtu.be/aKcv3BfkqDQ"
tags: ["Unity", "Cinemachine", "RenderTexture", "Optimization"]
links: { git: "https://github.com/LimHyun-ji/AppleBox", doc: "https://www.miricanvas.com/ko/v/11mrvoy", video: "https://youtu.be/aKcv3BfkqDQ" }
---
## 프로젝트 소개
메타버스 공간에 여러 대의 카메라를 설치하고 영상을 녹화하는 영화 촬영 플랫폼입니다. 카메라 미리보기와 전환, 타임라인에 따라 카메라를 블렌딩하는 기능을 구현했습니다. 카메라가 늘어나면서 떨어진 프레임은 그래픽 최적화로 개선했습니다.
## 📚프로젝트 자료
↘️클릭 시 원본 링크로 이동합니다
### [코드 분석 및 기술소개서](https://www.miricanvas.com/ko/v/11mrvoy)
### [Git Repository](https://github.com/LimHyun-ji/AppleBox)
## 💻담당 업무 및 해당 업무에서 사용된 기술
- <strong>영상 녹화 기능</strong>
- <strong>다중 카메라 관리</strong>
  - Camera Manager를 통해 current Camera와 List를 관리
  - Camera Switching 기능
  - 카메라 미리보기 - Render texture
  - 성능 최적화를 위해 사용하지 않는 카메라 Component비활성화 및 동시 녹화 삭제
- <strong>카메라 타임라인 기능 : Queue로 구현</strong>
  - 타임라인 시간 동안 배치된 타임라인 아이템을 지나치며 아이템의 index 를 Queue에 EnQueue
  - 이미 저장된 카메라 index를 만나면 Dequeue
  - 해당 과정을 통해 Camera전환 및 블렌딩 가능
- <strong>그래픽 최적화</strong>
  - Static 체크
  - Light baking
  - Occlusion Culling 
- <strong>UnityWebRequest 를 통한 Http 통신 </strong>
  - 서버와 통신을 통해 데이터 주고 받기 outPut에서 Key값으로 원하는 데이터 추출
## 📝프로젝트를 진행하며 배운 점📝
<div class="callout"><span class="ci">💡</span> <strong>성능 최적화 작업: Draw Call, 그래픽 최적화<br><br></strong>녹화 기능이 있는 프로젝트라 프레임 수와 성능 향상에 더욱 신경 썼습니다. 다중 카메라로 인해 렌더링이 메모리를 차지하여 카메라를 설치할수록 30fps까지 떨어지는 문제가 발생했습니다. 대기 중인 카메라는 모두 Component를 비활성화하고, 하나의 메인 카메라로 Virtual Camera의 우선순위를 바꿔가며 전환하고 녹화해 해결했습니다. 맵이 넓고 디테일한 오브젝트가 많아 생긴 성능 저하는 정적 오브젝트의 Static 체크, Light Baking, Occlusion Culling 등으로 렌더링 부하를 줄여 해결했습니다.<br><br>이 작업으로 게임 및 콘텐츠 개발에서 성능 최적화가 얼마나 중요한지 알게 됐고, 이후 작업에서도 불필요한 리소스를 최소화하고 그래픽 렌더링을 이해한 상태에서 작업하려고 노력했습니다.</div>
<div class="callout"><span class="ci">💡</span> <strong>카메라 타임라인 기능 <br></strong><br>카메라 타임라인은 Queue 자료구조로 구현했습니다. FIFO 특성을 이용해 시간이 흐르면 먼저 들어온 아이템부터 꺼내 쓰면서 카메라를 블렌딩하고 전환합니다. 타임라인 아이템은 인덱스와 시간 정보를 담은 Struct로 만들어 Queue에서 직관적으로 관리했습니다.<br><br>자료구조와 알고리즘이 실제 프로젝트에도 자주 쓰인다는 것을 체감했고, 효율적인 알고리즘으로 기능을 직관적으로 구현하려고 노력했습니다.</div>
