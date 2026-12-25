---
layout: project
order: 2.5
title: "렌더링 — 스텐실 비트 레이아웃 · UI 파티클 회전 · 렌더타겟"
role: "Client Developer · 아트 · 엔진 경계 작업"
period: "2024 — 현재"
summary: "커스텀 뎁스 스텐실의 값 체계 설계, 비균일 스케일에서 깨지던 UI 파티클 회전 보정, SceneCapture 렌더타겟 비용 제어."
tags: ["렌더링", "런타임 아키텍처", "게임 수학"]
---

## 문제 해결 요약

<div class="cases">
  <div class="case">
    <p class="case-title">스텐실 한 칸을 두고 상태와 이펙트가 경쟁</p>
    <dl>
      <dt>문제</dt><dd>메시당 커스텀 스텐실은 <code>uint8</code> 하나뿐인데 가림 · 선택 · 액션이 우선순위로 그 한 칸을 차지하는 구조라, 등급 이펙트를 얹으면 둘 중 하나가 사라짐</dd>
      <dt>해결</dt><dd>1바이트를 상위 4비트(상태) · 하위 4비트(이펙트)로 나눠 합성. 상태를 <strong>상위</strong>에 둬서 같은 상태가 연속 구간을 이루게 함</dd>
      <dt>결과</dt><dd>상태와 이펙트를 동시에 표현하면서, 범위로 비교하던 기존 머티리얼은 비교식을 바꾸지 않고 그대로 사용</dd>
    </dl>
    <a class="case-more" href="#case-stencil">자세히 ↓</a>
  </div>
  <div class="case">
    <p class="case-title">UI 파티클이 부모 스케일에 따라 어긋남</p>
    <dl>
      <dt>문제</dt><dd>회전각을 <code>cos = A / √(B² + D²)</code>로 근사해 X · Y 스케일이 다르면 값이 틀리고, <code>cos</code>가 1을 넘으면 <code>√(1 − cos²)</code>가 NaN</dd>
      <dt>해결</dt><dd>누적 트랜스폼 행렬에서 <code>Atan2(B, A)</code>로 각을 직접 구하고, 스케일 → 회전 순서로 교정. 크기만 회전하고 빠뜨렸던 위치에도 회전 적용</dd>
      <dt>결과</dt><dd>비균일 스케일 · 회전이 걸린 부모 위젯에서도 파티클이 제자리에 표시</dd>
    </dl>
    <a class="case-more" href="#case-slate-transform">자세히 ↓</a>
  </div>
  <div class="case">
    <p class="case-title">연출용 렌더타겟이 상시 캡처</p>
    <dl>
      <dt>문제</dt><dd>순례 주사위를 <code>SceneCapture2D</code>로 UI에 띄우는데, 연출을 보지 않는 동안에도 캡처가 돌아 모바일에서 불필요한 렌더 비용 발생</dd>
      <dt>해결</dt><dd>캡처 컴포넌트를 기본 비활성으로 두고 주사위 연출 시작 · 종료 시점에만 토글, 조명은 LightChannel을 분리해 레벨 광원과 분리</dd>
      <dt>결과</dt><dd>연출 구간 밖에서 캡처 비용 제거, 연출 품질은 전용 조명으로 유지</dd>
    </dl>
    <a class="case-more" href="#case-rendertarget">자세히 ↓</a>
  </div>
</div>

## 개요

- 게임플레이 코드와 **아트 · 엔진 쪽 산출물이 만나는 경계**에서 한 작업. 머티리얼 · 포스트프로세스는 아트에서, 그 값을 무엇으로 채울지와 언제 켤지는 클라이언트에서 정하는 구간
- 외형 데이터 구조는 [외형 시스템 페이지](/projects/visualdata/), 측정 기반 최적화는 [퍼포먼스 최적화 페이지](/projects/optimization/) 참고

## 구현 내용

<div id="case-stencil" class="case-anchor"></div>

### 스텐실 — 1바이트를 상태 · 이펙트 두 칸으로

커스텀 뎁스 스텐실은 메시당 `uint8` 한 칸입니다. 가림 · 선택 · 액션 세 소스가 우선순위로 그 한 칸을 가져가는 구조였는데, 여기에 등급 외형 이펙트(갓아머 · 영체 G6)를 올려야 했습니다. 같은 칸을 두고 경쟁시키면 캐릭터를 선택하는 순간 등급 이펙트가 꺼집니다.

- 두 값은 성질이 다름에 주목: <strong>상태</strong>는 매 순간 바뀌고 소스끼리 경쟁하지만, <strong>이펙트</strong>는 외형 데이터에 고정되어 경쟁 대상이 아님 → 우선순위를 더 얹을 게 아니라 <strong>자리를 나눠야</strong> 하는 값

<img class="diagram fig" src="/images/diagrams/stencil-bits.svg" alt="커스텀 스텐실 1바이트를 상위 4비트 상태(ESolStencilType) · 하위 4비트 이펙트(ESolEffectStencilType)로 나눈 구조. 예시로 Select(3)와 GodArmor_G6(1)을 합성하면 00110001 = 49. 아래는 상태를 상위에 뒀을 때 한 상태가 16칸 연속 구간을 차지해 범위 비교가 가능한 반면, 하위에 두면 같은 Select가 3, 19, 35, 51, 67로 16 간격으로 흩어져 범위 비교가 불가능함을 비교" />

  ```cpp
  // 상위(상태) / 하위(이펙트)를 한 바이트로 합성
  namespace SolStencilBits
  {
      constexpr uint8 EffectBitCount = 4;
      constexpr uint8 EffectMask = (1 << EffectBitCount) - 1;        // 0b0000'1111
      constexpr uint8 BaseMask   = static_cast<uint8>(~EffectMask);  // 0b1111'0000

      constexpr uint8 Compose(ESolStencilType Base, ESolEffectStencilType Effect)
      {
          return ((static_cast<uint8>(Base) << EffectBitCount) & BaseMask)
               | (static_cast<uint8>(Effect) & EffectMask);
      }
  }
  ```

- <strong>상태를 상위에 둔 이유</strong> — 기존 포스트프로세스 머티리얼이 스텐실을 <strong>범위로</strong> 비교하고 있었기 때문. 상태가 상위면 한 상태가 연속 구간을 차지해 비교식을 그대로 쓸 수 있지만, 하위에 두면 같은 상태가 16 간격으로 흩어져 범위 비교가 깨짐
- 두 enum은 값이 머티리얼의 비교 상수와 1:1이므로, <strong>새 항목은 뒤에만 추가하고 기존 값은 재배열 · 재사용하지 않는다</strong>는 규칙을 헤더 주석으로 못박음
- 이펙트 값은 외형 데이터(`VisualGameData_GodArmor` · `_Spirit`)가 소유하고, 모듈 로드가 끝난 시점에 상태 요청과 합성해 한 번만 적용. 풀에 반환될 때 함께 초기화하고, 비트 해석은 머티리얼 함수(`MF_StencilBase` · `MF_StencilEffect`)로 묶어 머티리얼마다 다시 깔지 않게 함

<div id="case-slate-transform" class="case-anchor"></div>

### Slate 렌더 트랜스폼 — 비균일 스케일에서 깨지던 회전

UI 파티클의 화면 위치를 계산하는 부분입니다. 부모 위젯에 회전이나 서로 다른 X · Y 스케일이 걸리면 파티클이 제자리를 벗어났습니다.

- 누적 렌더 트랜스폼 행렬 `[A B; C D]`에서 코사인을 `A / √(B² + D²)`로 근사하고 있었음 — 분모가 서로 다른 축의 성분을 섞은 값이라 <strong>균일 스케일에서만</strong> 맞는 식이고, `cos`가 1을 넘으면 `√(1 − cos²)`가 <strong>NaN</strong>
- 같은 함수 안에서 부모 각도는 이미 `Atan2(B, A)`로 구하고 있었으므로, 코사인만 따로 근사할 이유가 없었음

  ```cpp
  // 변경 전 — 균일 스케일 가정, cos > 1이면 NaN
  float Cosvalue = A / FMath::Sqrt((B*B + D*D));
  float Sinvalue = FMath::Sqrt(1 - Cosvalue * Cosvalue) * (B > 0 ? 1 : -1);

  // 변경 후 — 행렬에서 각을 직접 구하고 삼각함수로 환원
  float TotalAngle = FMath::Atan2(B, A);
  float Cosvalue = FMath::Cos(TotalAngle);
  float Sinvalue = FMath::Sin(TotalAngle);
  ```

- 이어서 변환 순서를 <strong>스케일 → 회전</strong>으로 교정하고, 중심 보정용 크기만 회전시키고 빠뜨렸던 파티클 위치에도 부모 회전을 적용

<div id="case-rendertarget" class="case-anchor"></div>

### SceneCapture 렌더타겟 — 연출 구간에만

순례 주사위는 실제 3D 액터를 `SceneCapture2D`로 찍어 UI 머티리얼에 올리는 연출입니다. 품질을 맞추는 쪽과 비용을 깎는 쪽이 한 번씩 필요했습니다.

- <strong>조명 분리</strong> — 캡처 대상이 레벨 광원의 영향을 받아 장소마다 밝기가 달라지던 것을, LightChannel을 분리하고 SceneCapture의 SkyLight를 끄는 방식으로 전용 조명만 받도록 고정
- <strong>캡처 비용 제어</strong> — 캡처 컴포넌트는 켜져 있는 동안 계속 장면을 다시 그림. 주사위 연출은 간헐적인데 캡처는 상시였음 → 레벨에 배치된 캡처 액터를 비활성으로 시작시키고, 주사위 결과 수신 · 시퀀스 종료 시점에만 `SetVisibility`로 토글
- 렌더타겟을 받는 UI 머티리얼이 모바일 기기에서 의도대로 나오지 않아 노드 구성을 수정. 별자리 연출도 같은 맥락으로 배경 차폐와 Local PostProcess 설정을 레벨에 적용해 배경 노출과 톤을 장소와 무관하게 고정
