---
title: "파티클 필터 Localization — 측정 모델(Measurement Model)"
authors: [hangyo-cho, jeongsang-ryu]
date: 2026-07-02 13:00:00 +0900
categories: [racing stack, state estimation]
tags: [localization, particle-filter, raycasting, amcl, measurement-model]
image:
  path: /assets/img/posts/pf-measurement-model/hero.png
lang: ko
lang_ref: pf-measurement-model
math: true
---

지난 [모션 모델]({{ site.baseurl }}/posts/pf-motion-model/)에서는 오도메트리의 불확실성만큼 파티클을 맵 위에 퍼뜨려 보았습니다. 이제는 흩어진 수많은 파티클 중 *'누가 진짜 내 위치에 있는지'* 를 가려낼 차례입니다. 이때 쓰는 것이 **측정 모델(Measurement Model)**, 또는 **센서 모델(Sensor Model)** 입니다.

모션 모델이 *'내가 어디쯤 와 있을까?'* 를 추측하는 과정이라면, 측정 모델은 *'내 눈앞의 이 풍경이 내 추측과 얼마나 일치하는가?'* 를 채점하는 과정입니다. 측정 모델은 각 파티클이 자기 위치에 있다고 가정했을 때 관측될 **가상 스캔**을 예상하고, 이를 실제 로봇이 관측한 데이터와 비교합니다. 두 데이터가 비슷할수록 그 파티클이 실제 위치일 확률이 높다고 보고 **높은 가중치(weight)** 를, 다르면 낮은 가중치를 줍니다. 이 과정을 거쳐야 이어지는 리샘플링에서 진짜 위치에 가까운 파티클만 살아남아 뭉칩니다.

그렇다면 이 측정 모델을 어떻게 구현할까요?

## 1. 가상 라이다 매칭(Raycasting)의 한계와 연산 병목

가장 직관적인 센서 모델은, 각 파티클의 가상 자세에서 점유격자지도(Occupancy Grid Map)를 향해 가상의 레이를 쏘아 거리를 계산하는 **레이캐스팅(Raycasting)** 방식입니다.

흔히 쓰는 레이캐스팅은 **브레젠험(Bresenham)** 이나 **DDA** 로 격자 지도의 셀을 하나하나 훑으며 벽을 찾아내야 하므로 연산량이 매우 무겁습니다.

- 파티클 개수: $M$ (예: 1000)
- 라이다 레이 개수: $N$ (예: 채널당 360)
- **총 연산량: 매 루프마다 $O(M \times N)$ 번의 레이트레이싱**

이 작업은 모션 모델 업데이트와 비교가 안 될 정도로 무겁습니다. CPU 단일 스레드로는 실시간성(최소 20Hz)을 확보하기가 거의 불가능합니다.

### Jetson Orin에서 GPU 빌드가 강조되는 이유

다행히 레이캐스팅은 **각 파티클·각 레이의 연산이 서로 완벽히 독립**입니다. 즉, *당혹스러울 만큼 병렬화하기 쉬운(Embarrassingly Parallel)* 구조입니다. 수천 개의 코어를 가진 NVIDIA Jetson Orin 같은 임베디드 보드에서 CUDA 기반 GPU 가속으로 빌드하면, 수천 개 파티클의 레이캐스팅을 동시에 처리해 연산 속도를 획기적으로 끌어올릴 수 있습니다.

## 2. 연산을 줄이는 대안: AMCL의 룩업 테이블(Likelihood Field)

하드웨어 자원이 제한적이거나 GPU 없이 CPU만으로 빠른 연산을 확보해야 한다면 어떻게 할까요? ROS의 표준 패키지 **AMCL(Adaptive Monte Carlo Localization)** 은 완전히 다른 패러다임인 **가능도 필드(Likelihood Field / Distance Transform)** 방식을 씁니다.

### 핵심 아이디어: 가상 라이다를 쏘지 말자

레이캐스팅이 무거운 이유는 *'지도 내부를 통과하며 벽을 찾는 과정'* 때문입니다. 그렇다면 반대로, 지도의 **모든 셀마다 가장 가까운 벽까지의 거리를 미리 계산(pre-computation)** 해 두면 어떨까요?

- **사전 연산 (Offline)** — 지도를 로드할 때 **거리 변환(Distance Transform)** 으로 각 셀에서 가장 가까운 벽까지의 거리가 적힌 룩업 테이블을 메모리에 구워둡니다.
- **실시간 연산 (Online)** — 센서 업데이트마다, 가상 라이다를 쏠 필요 없이 실제 스캔의 **종점(end point)** 좌표를 각 파티클 자세 기준으로 지도에 **투영(projection)** 만 합니다.
- **가중치 매칭** — 투영된 종점 셀이 벽과 얼마나 떨어져 있는지 테이블에서 **$O(1)$** 로 즉시 읽어 확률(가중치)을 계산합니다.

| 비교 항목 | 레이캐스팅 (우리 방식) | 가능도 필드 (AMCL 방식) |
|:---|:---|:---|
| 실시간 연산량 | 매우 높음 (격자 탐색) | **매우 낮음** (좌표 투영 + 룩업) |
| 메모리(RAM) 점유 | **낮음** (기본 격자 지도만) | 매우 높음 (정밀 거리 필드 테이블) |
| 하드웨어 최적화 | GPU 병렬 가속에 최적 | CPU 멀티코어만으로 실시간 가능 |
| 동적 장애물 강건성 | 맵 뒤의 벽을 인지, 비교적 강인 | 맵에 없는 장애물(상대차) 종점 시 오차 ↑ |

## 3. 다양한 레이캐스팅 기법과 트레이드오프

가상 라이다 매칭도 단순히 격자를 하나씩 훑는 브레젠험만 있는 것은 아닙니다. 하드웨어·메모리 제약에 따라 다양한 최적화 기법을 적용할 수 있습니다.

- **Bresenham / DDA** — 방문 셀을 하나씩 검사. 사전 계산이 필요 없고 맵 데이터만 있으면 되지만, 연산량이 많고 격자 단위 정밀도.
- **레이 마칭 (Sphere Tracing)** — 거리 변환 맵을 1회 사전 계산. 각 위치에서 벽까지의 최소 거리만큼 빈 공간을 한 번에 크게 점프하며 탐색 속도를 높임.
- **CDDT / PCDDT** — 방향별 룩업 테이블을 생성·압축 저장. 2개를 조회해 보간하며, 가지치기로 연산량을 줄임.
- **Giant LUT** — 모든 $x, y, \theta$ 결괏값을 전부 미리 구움. 1번의 $O(1)$ 조회로 끝나 가장 빠르지만, 항목이 기하급수적으로 늘어 엄청난 RAM을 소모.
- **선분 해석 (Analytic)** — 격자를 쓰지 않고 선분 리스트를 직접 검사. 격자 해상도와 무관하게 정확한 정밀도.

아래 데모에서 여러 레이캐스팅 기법이 격자 지도 위에서 어떻게 벽을 찾는지, 방식별 특성을 직접 확인해보세요.

<iframe src="{{ site.baseurl }}/assets/img/posts/pf-measurement-model/raycasting.html" title="Raycasting 기법 비교 데모" loading="lazy" style="width:100%;height:640px;border:1px solid #2a3550;border-radius:8px;"></iframe>

## 4. 가중치 계산 (Weight Computation)

가상 스캔을 만들었거나 룩업 테이블에서 거리를 읽어 왔다면, 이제 실제 라이다 스캔과 비교해 점수를 매길 차례입니다. 각 파티클의 가상 스캔과 실제 스캔의 차이를 **가우시안 분포** 식에 넣어 확률값을 구합니다.

$$
p(o_t \mid \bar{x}_t^i) = \frac{1}{\sigma\sqrt{2\pi}}\, e^{-\frac{(o_t - r^i)^2}{2\sigma^2}}
$$

여러 레이($k$)에 대해서는 각 레이의 확률을 곱해 파티클의 최종 가중치를 얻습니다.

$$
w^i \propto \prod_k \exp\!\left(-\frac{\left(z_k^{\text{obs}} - z_k^{\text{exp}}\right)^2}{2\sigma^2}\right)
$$

의미는 단순합니다. 파티클 위치에서 **예상되는 스캔이 실제 관측과 가까울수록**, 그 파티클은 **기하급수적으로 더 큰 가중치**를 받습니다.

아래 데모에서 예상 거리와 실제 관측의 차이(오차)에 따라 가우시안 점수가 어떻게 매겨지는지, 그리고 여러 레이의 점수가 곱해져 하나의 파티클 최종 가중치가 되는 과정을 직접 확인해보세요.

<iframe src="{{ site.baseurl }}/assets/img/posts/pf-measurement-model/sensor_model_score.html" title="Sensor model — measurement likelihood score 데모" loading="lazy" style="width:100%;height:640px;border:1px solid #2a3550;border-radius:8px;"></iframe>

## 5. 리샘플링과 최종 위치 결정 (Resampling & Final Pose)

가중치 계산이 끝나면, 점수가 높은 파티클을 살리고 낮은 파티클을 버리는 **리샘플링**을 수행합니다. 보통 누적 가중치 분포 위에서 $1/M$ 간격으로 균등하게 샘플링합니다. 이렇게 하면 가중치가 큰 파티클은 자연스럽게 여러 번 선택되어 복제되고, 0에 가까운 파티클은 도태됩니다.

리샘플링을 거치면 살아남은 파티클이 실제 로봇 위치 주변으로 조밀하게 군집합니다. 이때 **가장 빈번한 파티클 위치**를 고르거나, **전체 분포의 기댓값**을 계산해 로봇의 최종 추정 포즈로 확정합니다.

## 마무리

측정 모델은 결국 라이다 데이터를 바탕으로 수많은 가설을 평가하고(가중치), 좋은 가설만 추려(리샘플링) 최종 정답을 도출하는 핵심 과정입니다.

레이싱 스택을 설계할 때는 유명한 알고리즘을 그대로 가져다 쓰는 것을 넘어 **하드웨어 아키텍처와 컴퓨팅 자원의 한계**를 함께 고려해야 합니다.

- 강력한 내장 GPU가 있다면 → **병렬성을 극대화한 레이캐스팅** 기반 스택 고도화가 유리
- CPU 위주 임베디드 환경이라면 → 메모리를 더 내주더라도 $O(1)$ 연산을 보장하는 **거리 변환 기반 AMCL** 채택이 영리한 선택

## 참고자료

- [https://www.youtube.com/watch?v=SRBdpoPl57Q](https://www.youtube.com/watch?v=SRBdpoPl57Q)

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
