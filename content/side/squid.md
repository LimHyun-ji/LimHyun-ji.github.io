---
title: "오징어게임 VR"
subtitle: "무궁화 꽃이 피었습니다 · 기업 연계"
engine: "Unreal / BP·C++"
period: "2021.11"
team: "개발자 2 · 모델러 2"
status: ""
image: "/images/yt/squid.jpg"
video: "https://youtu.be/hiWAjNyuSsM"
tags: ["Unreal", "VR", "Blueprint", "OnlineSubsystem", "멀티플레이"]
links: { git: "", doc: "", video: "https://youtu.be/hiWAjNyuSsM" }
---
## 프로젝트 소개
기업 연계 프로젝트로 진행하였으며 드라마 ‘오징어 게임’ 내의 ‘무궁화 꽃이 피었습니다’ 를 VR화한 게임입니다. AI탐지 기술과 유저들과의 멀티플레이로 몰입감 있게 게임을 즐길 수 있습니다.
## 💻담당 업무 및 해당 업무에서 사용된 기술
<strong>Unreal 엔진 Blueprint 80/C++20</strong>
- <strong>멀티플레이 다중 서버 - 검색, 찾기, 호스트 (Steam VR 연동)</strong>
  Unreal 엔진 내의 OnlineSubsystem을 이용해 구축
  단일 서버가 아닌 여러 호스트들의 서버 생성 및 검색이 가능해야 하므로 
  서버 생성 시 요구되는 사항(이름, 게임 중 유무, 현재 참여 인원)등을 구조체로 만들어
  배열로 받아와 출력
- <strong>AI 참가자들의 자연스러운 움직임 구현</strong>
  특정 범위 내 랜덤 위치에서 생성되며 
  출발, 멈춤 시각, 속도 등을 모두 다르게 설정하여 자연스러운 움직임을 구현
- <strong>참가자들 ScoreBoard 구현</strong>
  참가자들의 SteamID를 받아오고
  스코어보드에 점수를 기준으로 내림차순 정렬
## 📝프로젝트를 진행하며 배운 점📝
<div class="callout"><span class="ci">💡</span> <strong>멀티 플레이 내 동기화<br><br></strong>개발 도중 클라이언트와 서버의 행동이 제대로 동기화되지 않아 게임 진행에 어려움을 겪었습니다. 특히 점수판은 타인의 점수를 받아오지 못해 순위를 매길 수 없었습니다. <br><br>클라이언트의 행동이 로컬에서만 이루어지고 서버로 전송되지 않는 것이 원인임을 확인하고 Unreal 엔진의 네트워크 기능을 재검토했습니다. 이후 클라이언트의 행동을 Run On Server로 실행한 뒤 Multicast로 다시 전송했습니다. 이 과정에서 두 함수를 각각 언제 쓰는지, 멀티 게임에서 동기화가 왜 중요한지 알게 됐습니다. 멀티플레이 구현이 싱글 플레이와 어떻게 다른지 이해했고, 타인과의 접촉이라는 멀티플레이의 장점을 살리기 위해 안정적인 서비스를 구축하려고 노력했습니다.</div>
