---
title: "파티클 필터 Localization — 모션 모델(Motion Model)"
authors: [hangyo-cho, jeongsang-ryu]
date: 2026-07-02 12:00:00 +0900
categories: [racing stack, state estimation]
tags: [localization, particle-filter, odometry, motion-model]
image:
  path: /assets/img/posts/pf-motion-model/hero.png
lang: ko
lang_ref: pf-motion-model
math: true
---

자율주행 자동차나 로봇이 스스로 주행하기 위해 가장 먼저 풀어야 할 숙제는 *"내가 지금 맵 어디에 있는가"* 를 아는 것입니다. 하지만 현실 세계의 센서는 해상도 한계와 노이즈가 있고, 모터나 구동축 역시 마모·제어 노이즈 때문에 완벽하게 움직이지 못합니다.

이 글에서는 이러한 로봇의 본질적인 불확실성을 다루기 위해 선택한 **파티클 필터(Particle Filter)** 가 어떤 알고리즘인지 알아보고, 위치 추정 스택의 첫 단추를 채우는 **모션 모델(Motion Model)** 의 핵심 디테일을 정리합니다.

## 1. 파티클 필터란 무엇인가

![파티클이 실제 위치로 수렴해 가는 과정](/assets/img/posts/pf-motion-model/pf-story.gif){: width="360" }

![파티클 필터의 개념](/assets/img/posts/pf-motion-model/pf-concept.png){: width="480" }

파티클 필터는 한 문장으로, **"수많은 가상의 로봇(파티클)을 맵 위에 뿌려놓고, 실제 센서 데이터와 가장 비슷한 파티클만 살려내며 위치를 좁혀가는"** 알고리즘입니다. 확률 분포를 복잡한 해석적 수식이 아니라 유한한 개수의 샘플(파티클) 집합으로 **비모수적(non-parametric)** 으로 표현하는 것이 핵심입니다.

기본적으로 파티클 필터는 로봇의 움직임을 예측하는 **모션 모델(Motion Model)** 과, 센서 관측을 평가하는 **측정 모델(Measurement Model, Sensor Model)** 로 구성됩니다. 주행하는 동안 다음 3단계를 끊임없이 반복합니다.

1. **모션 업데이트 (Motion Model)** — 로봇의 이동 명령(control input / odometry)을 바탕으로 모든 파티클을 이동시킵니다.
2. **가중치 평가 (Sensor Model)** — 각 파티클 위치에서 가상의 센서 스캔을 만들어 실제 라이다 관측과 비교하고, 사후 확률에 따라 가중치를 매깁니다.
3. **리샘플링 (Resampling)** — 가중치가 높은 파티클은 여러 개로 복제하고, 낮은 파티클은 소멸시켜 새로운 파티클 집합을 만듭니다.

중요한 성질 하나. 파티클 필터는 **초기 위치를 전혀 모르는 상태(Global Localization)** 에서도 정답을 찾아갈 수 있습니다. 처음엔 파티클이 맵 전체에 균일하게 퍼져 있어도, 로봇이 움직이며 센서 데이터를 얻을수록 점차 실제 위치 주변으로 뭉치게 됩니다.

## 2. 왜 파티클 필터를 골랐나

위치 추정에는 확장 칼만 필터(EKF)나 결정론적 ICP 매칭 등 여러 대안이 있습니다. 그럼에도 파티클 필터를 택한 핵심 이유는 **불확실성(uncertainty)을 명시적으로 다루면서 여러 가능성을 동시에 열어둘 수 있기** 때문입니다.

- **다중 가설(Multi-hypothesis) 유지** — 위치의 불확실성을 명시적으로 다루며 여러 가능성을 동시에 추적합니다.
- **유사 지형에서의 강건함** — 똑같이 생긴 문이 여럿 있는 복도에서도 각 문 앞에 파티클(가설)을 분산시켜 오작동을 막습니다.
- **동적 수렴(Convergence)** — 로봇이 이동하며 새 센서 단서를 얻을수록, 분산됐던 파티클이 진짜 위치 하나로 강하게 수렴합니다.

| 비교 항목 | EKF-SLAM | ICP 매칭 | 파티클 필터 (우리 선택) |
|:---|:---|:---|:---|
| 초기값 의존도 | 높음 | 높음 (정답 근처여야 함) | **낮음** (Global Localization 가능) |
| 불확실성 처리 | 단일 가우시안 분포 한계 | 제한적 (결정론적 최적화) | **비모수적 확률 분포, 다중 가설** |
| 출력 특성 | 비교적 매끄러움 | 매끄러움 | 확률적, 분산됨 (미세한 떨림 존재) |
| 환경 적응력 | 선형적 환경에 국한 | 정적 격자 맵 필요 | **모호·복잡한 구조에 매우 강함** |

센서·구동부 노이즈가 크고 때로는 초기 위치 힌트가 부족한 모호한 주행 환경을 돌파해야 할 때는, 확률적으로 접근하는 파티클 필터가 가장 강력한 무기가 됩니다.

## 3. 레이싱 스택에서 휠 오도메트리(Wheel Odometry)의 의미

이제 첫 단계인 모션 모델을 깊게 파고들어 봅시다. 파티클 필터가 전역 탐색에 강하다고 해서, 매 프레임 아무 힌트 없이 수천 개의 파티클을 무작위로 뿌리는 것은 컴퓨팅 자원 낭비입니다.

여기서 기준점 역할을 하는 것이 **휠 엔코더와 IMU를 조합한 휠 오도메트리**입니다. 오도메트리를 통해 *"직전 프레임에서 차가 대략 이만큼 움직였다"* 는 제어 입력을 실시간으로 받기 때문에, 파티클 필터는 엉뚱한 공간을 뒤지는 대신 로봇이 존재할 법한 영역 근처에 가설(파티클)을 효율적으로 집중시킬 수 있습니다.

## 4. 오도메트리의 불확실성과 프로세스 노이즈(Process Noise)

현실의 레이싱카는 오도메트리 수치만큼 완벽하게 궤적을 그리지 않습니다.

- 고속 주행·급선회 시 타이어와 노면 사이에 **미끄러짐(slippage)** 이 필연적으로 발생합니다.
- 가감속이 격해지면 슬립으로 엔코더 값에 오차가 누적됩니다.

그래서 모션 모델을 구현할 때, 직전 파티클 위치에 오도메트리 변위만 단순히 더하는 **결정론적 방식은 쓰면 안 됩니다.** 직선 이동 거리와 회전각을 적용할 때, 반드시 각각 **독립적인 가우시안 노이즈(Gaussian noise)** 를 샘플링해 명시적으로 더해 줘야 합니다.

이 노이즈는 *"시간이 흐를수록, 이동 거리가 길어질수록 차량 위치의 불확실성이 사방으로 커진다"* 는 실제 물리 현상을 수학적으로 반영하는 장치입니다.

## 5. 핵심 디테일: 불확실성 파라미터 튜닝과 파티클의 거동

이 모션 모델의 가우시안 노이즈 파라미터는 **휠 오도메트리의 불확실성**을 반영한 값입니다. 이 값을 어떻게 설정하느냐에 따라 모션 업데이트 직후 파티클의 분산 반경이 결정되고, 이는 곧 **리샘플링 단계의 성패**를 가릅니다.

### 1) 너무 작게 튜닝한 경우 (Underestimation)

- **현상** — 필터가 오도메트리를 과신합니다. 모션 업데이트를 거쳐도 파티클이 퍼지지 않고 한 점처럼 뭉친 채 이동합니다.
- **문제** — 코너에서 조금이라도 슬립이 나는 순간, 실제 위치(ground truth)가 파티클 분포를 아예 벗어나 버립니다. 이렇게 되면 센서 매칭·리샘플링을 거쳐도 정답 근처에 살아남은 파티클이 하나도 없어, 필터가 엉뚱한 곳을 가리키며 **발산(divergence)** 합니다.

### 2) 너무 크게 튜닝한 경우 (Overestimation)

- **현상** — 필터가 오도메트리를 불신합니다. 모션 업데이트마다 파티클이 가보지도 않은 사방으로 과도하게 퍼집니다.
- **문제** — 파티클이 너무 흩어져 리샘플링 때 넓은 범위가 가중치를 조금씩 나눠 갖습니다. 센서 매칭이 가중치를 확실히 몰아주지 못하는 구간에서는 파티클 중심이 이리저리 흔들리는 **노이즈성 출력**이 나와, 제어 스택에 불안정한 자세 정보를 공급합니다.

### 3) 최적의 튜닝 포인트 (Sweet Spot)

가장 이상적인 튜닝은 차량이 주행 중 겪을 수 있는 **'최대 슬립 오차 범위'를 간신히 감싸 안을 만큼만** 파티클을 넓히는 것입니다. 적절한 불확실성 파라미터를 부여하면 파티클이 정답을 충분히 내포하면서도 과도하게 분산되지 않습니다. 이 상태에서 센서가 유효한 환경(벽면·코너)을 인지해 가중치를 부여하면, 리샘플링 이후 파티클이 실제 위치를 중심으로 조밀하게 군집(cluster)하며 고속 주행 중에도 튀지 않는 매끄러운 궤적을 얻습니다.

아래 데모에서 불확실성 파라미터를 직접 조절하며, 파티클이 너무 뭉치거나(발산 위험) 너무 흩어지는(노이즈성 출력) 양극단과 그 사이의 sweet spot을 확인해보세요.

<iframe src="{{ site.baseurl }}/assets/img/posts/pf-motion-model/motion_model.html" title="Motion model — 불확실성 파라미터에 따른 파티클 거동 데모" loading="lazy" style="width:100%;height:640px;border:1px solid #2a3550;border-radius:8px;"></iframe>

물론 파라미터 튜닝으로 오차를 보완하는 것도 필수지만, 근본적으로는 **휠 오도메트리 자체가 정확할수록 훨씬 유리**합니다. 베이스 오도메트리가 정확하면 애초에 불확실성 파라미터를 작게 유지할 수 있고, 이는 불필요한 파티클 분산을 막아 연산 효율과 위치 추정 안정성을 극대화합니다.

## 마무리

파티클 필터의 모션 모델은 결국 **현실의 불확실성을 인정하고, 오도메트리 오차만큼 파티클을 영리하게 퍼뜨리는 과정**입니다.

이렇게 오도메트리 기반으로 적절히 확산된 파티클이 실제 라이다 스캔과 만나 어떻게 가중치를 얻고 최종 수렴하는지, 그리고 그 과정의 연산 병목을 해결하는 최적화 기법은 [파티클 필터 — 측정 모델(Measurement Model)]({{ site.baseurl }}/posts/pf-measurement-model/) 에서 이어갑니다.

## 참고자료

- [mit-racecar/particle_filter](https://github.com/mit-racecar/particle_filter.git)

<script>
(function () {
  function fit(f) {
    try {
      var d = f.contentDocument || f.contentWindow.document;
      var b = d.body;
      var h = Math.ceil(Math.max(b.scrollHeight, b.offsetHeight, b.getBoundingClientRect().bottom));
      if (h > 60) f.style.height = (h + 4) + "px";
    } catch (e) {}
  }
  function fitAll() {
    document.querySelectorAll('iframe[src*="/assets/img/posts/"]').forEach(function (f) {
      var run = function () { fit(f); setTimeout(function () { fit(f); }, 400); };
      if (f.contentDocument && f.contentDocument.readyState === "complete") run();
      f.addEventListener("load", run);
    });
  }
  if (document.readyState === "complete") fitAll(); else window.addEventListener("load", fitAll);
  var t; window.addEventListener("resize", function () { clearTimeout(t); t = setTimeout(fitAll, 200); });
})();
</script>
