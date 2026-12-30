---
title: "Pick a Car: the Cars in Our Simulator"
author: jeongsang-ryu
date: 2026-12-30 13:00:00 +0900
categories: [racing stack, environment]
tags: [simulation, mujoco, isaac, car model]
image:
  path: /assets/img/posts/simulator-cars/hero.jpg
lang: en
lang_ref: simulator-cars
---

These are the seven cars we have modelled so far for our simulators. Pick one below to see it turn.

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
<div class="info"><div class="name">SRX8 GTE-R<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span class="run">drives in UR-MuJoCo</span><span>324 mm wheelbase</span><span>2D LiDAR</span><span>IMU</span></div><p>The car to start with. It drives in <a href="https://github.com/unicorn-racing/ur-mujoco/tree/main/srx8">UR-MuJoCo</a> on a CPU or a GPU, with a lighter mesh of the same car.</p></div>
</div>
<div class="car" id="slash-carbon">
<video src="/assets/img/posts/simulator-cars/slash-carbon.mp4" poster="/assets/img/posts/simulator-cars/slash-carbon.jpg" loop muted playsinline preload="none" aria-label="SLASH CARBON"></video>
<div class="info"><div class="name">SLASH CARBON<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span class="run">drives in UR-Isaac</span><span>carbon plate</span><span>2D LiDAR</span></div><p>A Traxxas Slash rebuilt on a carbon plate. It drives in <a href="https://github.com/unicorn-racing/ur-isaac">UR-Isaac</a>, which still uses an earlier mesh of this car.</p></div>
</div>
<div class="car" id="srx8-gte">
<video src="/assets/img/posts/simulator-cars/srx8-gte.mp4" poster="/assets/img/posts/simulator-cars/srx8-gte.jpg" loop muted playsinline preload="none" aria-label="SRX8 GTE"></video>
<div class="info"><div class="name">SRX8 GTE<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span>3D model</span><span>2D LiDAR</span><span>Mid-360 3D LiDAR</span></div><p>The SRX8 with a 3D LiDAR on top. Its very first version, UNICORN_5, drives in <a href="https://github.com/unicorn-racing/ur-isaac">UR-Isaac</a>; this newer model is a 3D model for now.</p></div>
</div>
<div class="car" id="slash-4x4">
<video src="/assets/img/posts/simulator-cars/slash-4x4.mp4" poster="/assets/img/posts/simulator-cars/slash-4x4.jpg" loop muted playsinline preload="none" aria-label="SLASH 4X4"></video>
<div class="info"><div class="name">SLASH 4X4<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span>3D model</span><span>stock chassis</span></div><p>The Traxxas Slash 4x4 on its stock chassis. A 3D model for now.</p></div>
</div>
<div class="car" id="fiesta">
<video src="/assets/img/posts/simulator-cars/fiesta.mp4" poster="/assets/img/posts/simulator-cars/fiesta.jpg" loop muted playsinline preload="none" aria-label="FIESTA"></video>
<div class="info"><div class="name">FIESTA<span class="kind">RoboRacer 1/10</span></div><div class="chips"><span>3D model</span><span>324 mm wheelbase</span><span>top plate</span></div><p>The Traxxas Fiesta rally car with a plate on top for the computer and sensors. A 3D model for now.</p></div>
</div>
<div class="car" id="hama">
<video src="/assets/img/posts/simulator-cars/hama.mp4" poster="/assets/img/posts/simulator-cars/hama.jpg" loop muted playsinline preload="none" aria-label="HAMA"></video>
<div class="info"><div class="name">HAMA<span class="kind">Off-road</span></div><div class="chips"><span>3D model</span><span>560 mm wheelbase</span><span>LiDAR</span><span>camera</span></div><p>A larger off-road car, not a RoboRacer car. A 3D model for now.</p></div>
</div>
<div class="car" id="f1">
<video src="/assets/img/posts/simulator-cars/f1.mp4" poster="/assets/img/posts/simulator-cars/f1.jpg" loop muted playsinline preload="none" aria-label="F1"></video>
<div class="info"><div class="name">F1<span class="kind">Full size</span></div><div class="chips"><span>3D model</span><span>3.4 m wheelbase</span></div><p>A full-size formula car, made for rendering tests. A 3D model for now.</p></div>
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

## Where to get them

| Car | Drives in | Files |
|---|---|---|
| SRX8 GTE-R | [UR-MuJoCo](https://github.com/unicorn-racing/ur-mujoco/tree/main/srx8) | [srx8/assets](https://github.com/unicorn-racing/ur-mujoco/tree/main/srx8/assets) (lighter mesh) |
| Slash carbon | [UR-Isaac](https://github.com/unicorn-racing/ur-isaac) | [chassis/carbon](https://github.com/unicorn-racing/ur-sim-assets/tree/main/car/chassis/carbon) (earlier mesh) |
| SRX8 GTE | [UR-Isaac](https://github.com/unicorn-racing/ur-isaac), first version (UNICORN_5) | [UNICORN_5.usd](https://github.com/unicorn-racing/ur-sim-assets/tree/main/car/vehicles/UNICORN) |
| Slash 4x4, Fiesta, HAMA, F1 | not yet | not published yet |

## About the pictures

- The white box on the RoboRacer cars is the detection box, which lets other cars see them with a LiDAR. It is centred over the rear axle. We added it for these pictures; the car files do not contain it yet.
- The cars are not shown to the same scale.
- We are still measuring the real cars. Some parts are estimated from photos and will change.

## Try it

[UR-MuJoCo](https://github.com/unicorn-racing/ur-mujoco) runs on any computer and is the easiest place to start. [UR-Isaac](https://github.com/unicorn-racing/ur-isaac) needs an NVIDIA GPU. The car, track and hall files are in [ur-sim-assets](https://github.com/unicorn-racing/ur-sim-assets).
