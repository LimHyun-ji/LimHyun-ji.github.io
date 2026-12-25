---
layout: project
order: 1
title: "외형 시스템"
role: "Client Developer · 핵심 담당"
period: "2023 — 현재"
summary: "모든 Entity에 외형을 세팅 · 로드하는 인게임 모듈과 데이터 소유 · 수명 구조."
tags: ["런타임 아키텍처", "메모리 최적화", "렌더링"]
---

<div class="shot-row">
  <figure><img src="/images/projects/visualdata/appearance-attachment.gif" alt="장비 교체 시 무기 · 방어구 Attachment가 소켓에 부착되며 외형이 바뀌는 모습" /><figcaption>외형 변경 — Attachment 교체</figcaption></figure>
  <figure><img src="/images/projects/visualdata/appearance-transition.gif" alt="외형 전환 연출과 함께 캐릭터 외형이 바뀌는 모습" /><figcaption>외형 변경 — 전이</figcaption></figure>
</div>

## 문제 해결 요약

<div class="cases">
  <div class="case">
    <p class="case-title">흩어진 외형 데이터 참조를 모듈 한 곳으로 정리</p>
    <dl>
      <dt>문제</dt><dd>모든 Entity가 VD 데이터를 각자 참조해, 언제 만들어지고 사라지는지 관리되지 않음</dd>
      <dt>해결</dt><dd>Module 시스템에서 각 Entity 타입별 Apply Module을 정의 후 필요한 컴포넌트에 데이터만 할당(필요 시 WeakPtr), 생명주기는 모듈 한 곳에서 관리</dd>
      <dt>결과</dt><dd>불필요한 전체 VD 데이터 참조 제거, 생명주기는 ModuleComponent 한 곳에서 관리</dd>
    </dl>
    <a class="case-more" href="#case-allocating">자세히 ↓</a>
  </div>
  <div class="case">
    <p class="case-title">UObject 최대 개수 초과 크래시</p>
    <dl>
      <dt>문제</dt><dd>VisualModule을 UObject로 만들어 Entity가 많은 장면에서 UObject 최대 개수 초과(Exceed)</dd>
      <dt>해결</dt><dd>UObject 대신 TSharedPtr 기반 경량 객체로 전환</dd>
      <dt>결과</dt><dd>Module이 UObject 개수 · GC 추적 대상에서 빠져 경량화</dd>
    </dl>
    <a class="case-more" href="#case-light-module">자세히 ↓</a>
  </div>
</div>

## 개요

- 외형을 코드에 하드코딩하지 않고, 데이터(VisualGameData)로 모듈을 생성 · 적용
- 모든 Entity 공통 단일 컴포넌트(`UVisualDataModuleComponent`)가 로드·적용·정리를 담당
- 전투 액션(몽타주 · ActionNotify)은 [전투 시스템 페이지](/projects/combat/), 에디터 저작 툴 · 데이터 export는 [VisualData 에디터 & Commandlet 페이지](/projects/visualdata-editor/) 참고
- 외형 데이터가 지정하는 **스텐실 값 체계**는 [렌더링 페이지](/projects/rendering/#case-stencil) 참고

<img class="diagram" src="/images/diagrams/visualdata-flow.svg" alt="VisualData 구성 구조: VisualGameData→UVisualDataModuleComponent(파츠 맵·현재 모듈 보유)→FVisualDataModuleBase 상속(PC·NPC·Spirit·Item·FieldObject·Totem)→FPCModuleAttachment 소켓 부착" />

## 구현 내용

<div id="case-allocating" class="case-anchor"></div>

### 인게임 모듈 컴포넌트 — 각 Entity에 Visual 세팅 · 로드

- 처음에는 여러 객체가 VisualData를 각자 들고 있어, 데이터가 언제 만들어지고 사라지는지가 흩어져 있었음
- 각 컴포넌트에는 필요한 데이터만 할당(필요하면 WeakPtr로 참조)하고, 데이터 생명주기는 모듈 한 곳에서 관리
- 모듈 생성은 `CreateModule` Factory로 통일
- 파츠별 스켈레탈 메시를 맵으로 보유, 데이터 변경 시 모듈 재생성 · 재적용

  ```cpp
  // 모든 Entity 공통 외형 컴포넌트 — 데이터 → 모듈 생성 → 적용 · 로드 · 정리
  class UVisualDataModuleComponent : public UActorComponent
  {
      void SetVisualGameData(const UVisualGameDataBase* Data);                    // 바뀌면 모듈 재생성 · 재적용
      virtual TSharedPtr<FVisualDataModuleBase> CreateModule(const UVisualGameDataBase* Data);   // Factory Method
      TMap<EVisualDataPartType, USkeletalMeshComponent*> PartMeshes;              // Master / Face / Torso / Helmet …
      TSharedPtr<FStreamableHandle> LoadAssets(const TArray<FSoftObjectPath>& Assets, FStreamableDelegate&& OnLoaded);
  };
  ```

<div id="case-light-module" class="case-anchor"></div>

- <strong>타입별 모듈 + 경량 폴리모피즘</strong>
  - `UObject` 대신 `TSharedPtr` 경량 모듈 채택 — 대량 Entity 생성 · GC 등록 · 추적 비용 회피
  - Entity 종류별 외형 규칙 차이 → 기존 슈퍼 클래스에서 `FVisualDataModuleBase` 상속 타입별 분리 Refactoring
  - `UObject`가 아니라 `Cast<>`를 쓸 수 없으므로 커스텀 RTTI(`ModuleCast<T>`)로 안전 다운캐스트

### 전이 규칙으로 부분 갱신 최적화

<img class="diagram fig" src="/images/diagrams/fig-transition.png" alt="외형 전이 규칙: 헬멧만 바꾼 경우 이전에는 Master · Face · Torso · Helmet · Attachment를 모두 다시 로드, 이후에는 Helmet만 교체. EvaluateTransitionRule이 NoUpdate · PartialUpdate · FullReset 판정" />

- 헬멧 하나만 바꿔도 전신 파츠와 Attachment를 전부 다시 로드하고 있었음 → 외형 데이터가 바뀔 때마다 모듈 전체를 다시 적용하는 구조였기 때문
- 다음 데이터와 현재 상태를 비교해 갱신 범위를 정하는 <strong>전이 규칙</strong> (`EvaluateTransitionRule`) 도입
  - <strong>NoUpdate</strong>: 동일 → 아무것도 안 함
  - <strong>PartialUpdate</strong>: 바뀐 파츠만 교체 (예: 헬멧만)
  - <strong>FullReset</strong>: 전면 재구성
- 실제 변경 파츠로 재로드 범위 한정 → 불필요한 전신 재로드 제거

<div id="case-attachment" class="case-anchor"></div>

### Attachment — 무기 / 방어구 / 헬멧

- PC 모듈은 방어구 · 헬멧 · 주 / 보조 무기를 <strong>소켓 기반 Attachment</strong>(`FPCModuleAttachment` 파생)로 부착
- 파츠마다 메시 · 추가 메시 · 이펙트를 한 번의 `FStreamableHandle`로 비동기 로드, 다시 로드하거나 Detach할 때 이전 핸들을 취소


### 로딩 · 렌더 최적화

- <strong>가시성 게이팅</strong>: VisualData <strong>로드가 끝난 Entity만 표시</strong> (`EntityVisibilityRule_VisualDataCompleted`) — 로딩 중 깜빡임 · 미완성 노출 방지
- <strong>렌더 비용 제어</strong>: `OptimizeLOD`(2) 이상에서 Helmet / Face 파츠를 숨기는 LOD별 파츠 통합 — 상세는 [퍼포먼스 최적화 페이지](/projects/optimization/) 참고
- OverrideMaterial: Material만 변경하여 에셋을 재사용할 수 있는 구조 지원
