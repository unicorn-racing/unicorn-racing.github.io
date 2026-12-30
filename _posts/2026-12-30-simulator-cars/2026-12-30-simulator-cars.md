---
title: "차를 골라 보세요: 우리 시뮬레이터의 차들"
author: jeongsang-ryu
date: 2026-12-30 13:00:00 +0900
categories: [racing stack, environment]
tags: [simulation, mujoco, isaac, car model]
image:
  path: /assets/img/posts/simulator-cars/hero.jpg
lang: ko
lang_ref: simulator-cars
---

지금까지 시뮬레이터용으로 모델링한 차 일곱 대입니다. 아래에서 차를 고르면 돌아가는 모습을 볼 수 있습니다.

<style>
article header .preview-img,article header .img-link{display:none}
.cs{background:#070910;border-radius:12px;overflow:hidden;color:#fff;margin:1rem 0}
.cs .car{position:relative;border-bottom:1px solid #1b2233}
.cs .car[hidden]{display:none}
.cs video{display:block;width:100%;aspect-ratio:16/9;margin:0;border-radius:0;cursor:pointer}
.cs .info{padding:.9rem 1.1rem 1rem;min-height:9.6rem}
.cs .name{font-size:1.55rem;font-weight:900;font-style:italic;line-height:1.2}
.cs .kind{color:#d6def0;font-size:.9rem;font-weight:600;margin-left:.6rem;font-style:normal}
.cs .chips{margin:.45rem 0 .5rem}
.cs .chips span{display:inline-block;font-size:.78rem;padding:.12rem .55rem;margin:0 .3rem .3rem 0;border-radius:5px;background:#262c3c;color:#c6d0e4}
.cs .chips .run{background:#2862eb;color:#fff;font-weight:700}
.cs .info p{margin:0;font-size:.95rem;color:#c6d0e4}
.cs .info a{color:#8ab4ff !important}
.cs .pick{display:none;grid-template-columns:repeat(7,1fr);gap:4px;padding:4px}
.cs.on .pick{display:grid}
.cs .pick button{padding:0;border:2px solid transparent;border-radius:6px;background:#0d111c;color:#9aa6c0;font-size:.68rem;font-weight:600;overflow:hidden;cursor:pointer;opacity:.6}
.cs .pick button:hover,.cs .pick button:focus-visible{opacity:1}
.cs .pick button[aria-pressed=true]{opacity:1;border-color:#5696ff;color:#fff}
.cs .pick i{display:block;aspect-ratio:3/2;background-size:cover;background-position:center}
.cs .pick b{display:block;padding:.25rem .1rem;font-weight:inherit;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
@media(max-width:600px){.cs .pick{grid-template-columns:repeat(4,1fr)}.cs .info{min-height:12rem}}
</style>

<div class="cs">
<div class="car" id="srx8-gte-r">
<video src="/assets/img/posts/simulator-cars/srx8-gte-r.mp4" poster="/assets/img/posts/simulator-cars/srx8-gte-r.jpg" loop muted playsinline preload="none" aria-label="SRX8 GTE-R"></video>
<div class="info"><div class="name">SRX8 GTE-R<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span class="run">주행 가능: UR-MuJoCo</span><span>휠베이스 324 mm</span><span>2D 라이다</span><span>IMU</span></div><p>처음 시작할 때 쓰는 차입니다. <a href="https://github.com/unicorn-racing/ur-mujoco/tree/main/srx8">UR-MuJoCo</a>에서 CPU와 GPU로 달립니다. 시뮬레이터에는 같은 차의 가벼운 메시가 들어 있습니다.</p></div>
</div>
<div class="car" id="slash-carbon">
<video src="/assets/img/posts/simulator-cars/slash-carbon.mp4" poster="/assets/img/posts/simulator-cars/slash-carbon.jpg" loop muted playsinline preload="none" aria-label="SLASH CARBON"></video>
<div class="info"><div class="name">SLASH CARBON<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span class="run">주행 가능: UR-Isaac</span><span>카본 판</span><span>2D 라이다</span></div><p>Traxxas Slash를 카본 판 위에 다시 만든 차입니다. <a href="https://github.com/unicorn-racing/ur-isaac">UR-Isaac</a>에서 달리며, 그쪽에는 아직 이전 메시가 들어 있습니다.</p></div>
</div>
<div class="car" id="srx8-gte">
<video src="/assets/img/posts/simulator-cars/srx8-gte.mp4" poster="/assets/img/posts/simulator-cars/srx8-gte.jpg" loop muted playsinline preload="none" aria-label="SRX8 GTE"></video>
<div class="info"><div class="name">SRX8 GTE<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span>3D 모델</span><span>2D 라이다</span><span>Mid-360 3D 라이다</span></div><p>위에 3D 라이다를 얹은 SRX8입니다. 맨 처음 판인 UNICORN_5는 <a href="https://github.com/unicorn-racing/ur-isaac">UR-Isaac</a>에서 달리고, 새로 만든 이 모델은 아직 3D 모델만 있습니다.</p></div>
</div>
<div class="car" id="slash-4x4">
<video src="/assets/img/posts/simulator-cars/slash-4x4.mp4" poster="/assets/img/posts/simulator-cars/slash-4x4.jpg" loop muted playsinline preload="none" aria-label="SLASH 4X4"></video>
<div class="info"><div class="name">SLASH 4X4<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span>3D 모델</span><span>순정 섀시</span></div><p>순정 섀시를 그대로 쓰는 Traxxas Slash 4x4입니다. 아직 3D 모델만 있습니다.</p></div>
</div>
<div class="car" id="fiesta">
<video src="/assets/img/posts/simulator-cars/fiesta.mp4" poster="/assets/img/posts/simulator-cars/fiesta.jpg" loop muted playsinline preload="none" aria-label="FIESTA"></video>
<div class="info"><div class="name">FIESTA<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span>3D 모델</span><span>휠베이스 324 mm</span><span>상판</span></div><p>Traxxas Fiesta 랠리카에 컴퓨터와 센서를 올릴 상판을 단 차입니다. 아직 3D 모델만 있습니다.</p></div>
</div>
<div class="car" id="hama">
<video src="/assets/img/posts/simulator-cars/hama.mp4" poster="/assets/img/posts/simulator-cars/hama.jpg" loop muted playsinline preload="none" aria-label="HAMA"></video>
<div class="info"><div class="name">HAMA<span class="kind">오프로드</span></div><div class="chips"><span>3D 모델</span><span>휠베이스 560 mm</span><span>라이다</span><span>카메라</span></div><p>RoboRacer 차가 아닌, 더 큰 오프로드 차입니다. 아직 3D 모델만 있습니다.</p></div>
</div>
<div class="car" id="f1">
<video src="/assets/img/posts/simulator-cars/f1.mp4" poster="/assets/img/posts/simulator-cars/f1.jpg" loop muted playsinline preload="none" aria-label="F1"></video>
<div class="info"><div class="name">F1<span class="kind">실제 크기</span></div><div class="chips"><span>3D 모델</span><span>휠베이스 3.4 m</span></div><p>렌더링 시험용으로 만든 실제 크기의 포뮬러 카입니다. 아직 3D 모델만 있습니다.</p></div>
</div>
<div class="pick">
<button type="button" aria-pressed="false"><i style="background-image:url(/assets/img/posts/simulator-cars/srx8-gte-r.jpg)"></i><b>SRX8 GTE-R</b></button>
<button type="button" aria-pressed="false"><i style="background-image:url(/assets/img/posts/simulator-cars/slash-carbon.jpg)"></i><b>SLASH CARBON</b></button>
<button type="button" aria-pressed="false"><i style="background-image:url(/assets/img/posts/simulator-cars/srx8-gte.jpg)"></i><b>SRX8 GTE</b></button>
<button type="button" aria-pressed="false"><i style="background-image:url(/assets/img/posts/simulator-cars/slash-4x4.jpg)"></i><b>SLASH 4X4</b></button>
<button type="button" aria-pressed="false"><i style="background-image:url(/assets/img/posts/simulator-cars/fiesta.jpg)"></i><b>FIESTA</b></button>
<button type="button" aria-pressed="false"><i style="background-image:url(/assets/img/posts/simulator-cars/hama.jpg)"></i><b>HAMA</b></button>
<button type="button" aria-pressed="false"><i style="background-image:url(/assets/img/posts/simulator-cars/f1.jpg)"></i><b>F1</b></button>
</div>
</div>

<script>
(function () {
  var box = document.querySelector('.cs'), cars = [].slice.call(box.querySelectorAll('.car')), keys = [].slice.call(box.querySelectorAll('.pick button'));
  function show(n, keep) {
    cars.forEach(function (c, i) { var v = c.querySelector('video'); c.hidden = i !== n; if (i === n) { var p = v.play(); if (p) { p.catch(function () {}); } } else { v.pause(); } });
    keys.forEach(function (k, i) { k.setAttribute('aria-pressed', i === n); });
    if (keep) { history.replaceState(null, '', '#' + cars[n].id); }
  }
  function fromHash() { var n = cars.findIndex(function (c) { return '#' + c.id === location.hash; }); show(n < 0 ? 0 : n, false); if (n >= 0) { box.scrollIntoView({ block: 'center' }); } }
  keys.forEach(function (k, i) { k.addEventListener('click', function () { show(i, true); }); });
  cars.forEach(function (c) { var v = c.querySelector('video'); v.addEventListener('click', function () { if (v.paused) { v.play(); } else { v.pause(); } }); });
  box.classList.add('on'); window.addEventListener('hashchange', fromHash); fromHash();
})();
</script>

## 어디서 받나요

| 차 | 달리는 곳 | 파일 |
|---|---|---|
| SRX8 GTE-R | [UR-MuJoCo](https://github.com/unicorn-racing/ur-mujoco/tree/main/srx8) | [srx8/assets](https://github.com/unicorn-racing/ur-mujoco/tree/main/srx8/assets) (가벼운 메시) |
| Slash carbon | [UR-Isaac](https://github.com/unicorn-racing/ur-isaac) | [chassis/carbon](https://github.com/unicorn-racing/ur-sim-assets/tree/main/car/chassis/carbon) (이전 메시) |
| SRX8 GTE | [UR-Isaac](https://github.com/unicorn-racing/ur-isaac), 첫 판(UNICORN_5) | [UNICORN_5.usd](https://github.com/unicorn-racing/ur-sim-assets/tree/main/car/vehicles/UNICORN) |
| Slash 4x4, Fiesta, HAMA, F1 | 아직 없음 | 아직 공개 전 |

## 그림에 대하여

- RoboRacer 차에 달린 흰 상자는 다른 차가 라이다로 알아볼 수 있게 하는 detection box입니다. 중심을 뒷바퀴 축에 맞췄습니다. 그림에만 더한 것이고, 차 파일에는 아직 없습니다.
- 차끼리의 크기 비율은 실제와 다릅니다.
- 실차 치수를 계속 재고 있습니다. 일부 부품은 사진으로 추정한 것이라 앞으로 바뀝니다.

## 직접 해 보기

[UR-MuJoCo](https://github.com/unicorn-racing/ur-mujoco)는 어떤 컴퓨터에서도 돌아가서 시작하기 가장 쉽습니다. [UR-Isaac](https://github.com/unicorn-racing/ur-isaac)에는 NVIDIA GPU가 필요합니다. 차, 트랙, 홀 파일은 [ur-sim-assets](https://github.com/unicorn-racing/ur-sim-assets)에 있습니다.
