---
title: "Particle Filter Localization — Motion Model"
authors: [hangyo-cho, jeongsang-ryu]
date: 2026-07-02 12:00:00 +0900
categories: [racing stack, state estimation]
tags: [localization, particle-filter, odometry, motion-model]
image:
  path: /assets/img/posts/pf-motion-model/hero.png
lang: en
lang_ref: pf-motion-model
math: true
---

The first problem an autonomous car or robot must solve to drive on its own is knowing *"where am I on the map right now."* But real-world sensors have resolution limits and noise, and motors and drivetrains never move perfectly either, due to wear and control noise.

This post looks at the **Particle Filter** — the algorithm we chose to handle this inherent uncertainty — and details the **Motion Model**, the first piece of the localization stack.

## 1. What Is a Particle Filter?

![Particles converging toward the true position](/assets/img/posts/pf-motion-model/pf-story.gif){: width="360" }

![The idea of a particle filter](/assets/img/posts/pf-motion-model/pf-concept.png){: width="480" }

In one sentence, a particle filter is an algorithm that **"scatters many virtual robots (particles) over the map, keeps only the particles most consistent with the real sensor data, and narrows down the position."** The key is representing the probability distribution **non-parametrically** — with a finite set of samples (particles) rather than a complex analytic formula.

A particle filter is built from a **Motion Model** that predicts the robot's motion and a **Measurement Model (Sensor Model)** that evaluates sensor observations. While driving, it endlessly repeats these three steps.

1. **Motion update (Motion Model)** — move every particle based on the robot's control input / odometry.
2. **Weighting (Sensor Model)** — at each particle's pose, generate a virtual sensor scan, compare it to the real LiDAR observation, and assign a weight by the posterior probability.
3. **Resampling** — replicate high-weight particles into several copies and kill off low-weight ones, forming a new particle set.

One important property: a particle filter can find the answer even **starting with no idea of the initial position (Global Localization)**. Even if particles are spread uniformly across the whole map at first, they gradually cluster around the true position as the robot moves and gathers sensor data.

## 2. Why We Chose a Particle Filter

There are several alternatives for localization — the Extended Kalman Filter (EKF), deterministic ICP matching, and more. We still chose a particle filter because it **explicitly handles uncertainty while keeping several possibilities open at once.**

- **Multi-hypothesis** — it explicitly models position uncertainty and tracks several possibilities simultaneously.
- **Robustness in ambiguous terrain** — even in a corridor with several identical-looking doors, it spreads particles (hypotheses) in front of each door to avoid misbehaving.
- **Dynamic convergence** — as the robot moves and gains new sensor cues, the scattered particles converge strongly onto a single true position.

| Criterion | EKF-SLAM | ICP matching | Particle Filter (our choice) |
|:---|:---|:---|:---|
| Initial-guess dependence | High | High (must be near the answer) | **Low** (Global Localization possible) |
| Uncertainty handling | Limited to a single Gaussian | Limited (deterministic optimization) | **Non-parametric, multi-hypothesis** |
| Output character | Relatively smooth | Smooth | Stochastic, scattered (slight jitter) |
| Environment adaptability | Confined to linear settings | Needs a static grid map | **Very strong on ambiguous/complex structure** |

When you must push through an ambiguous driving environment with large sensor/actuator noise and sometimes little initial-position hint, the probabilistic particle filter is the strongest weapon.

## 3. What Wheel Odometry Means in the Racing Stack

Now let's dig into the first step, the motion model. Just because the particle filter is strong at global search doesn't mean we should randomly scatter thousands of particles every frame with no hint — that wastes compute.

The reference point here is **wheel odometry, combining the wheel encoder and the IMU.** Because odometry gives, in real time, the control input *"the car moved roughly this much since the previous frame,"* the particle filter can efficiently concentrate its hypotheses (particles) near the region the robot is likely in, instead of searching the wrong space.

## 4. Odometry Uncertainty and Process Noise

A real race car does not trace its trajectory exactly as the odometry numbers say.

- At high speed and in sharp turns, **slippage** between tire and road inevitably occurs.
- With harsh acceleration/deceleration, slip accumulates error in the encoder values.

So when implementing the motion model, you must **not** use the deterministic approach of simply adding the odometry displacement to the previous particle pose. When applying the straight-line distance and the rotation angle, you must sample **independent Gaussian noise** for each and add it explicitly.

This noise is the device that mathematically reflects the real physical fact that *"as time passes and the traveled distance grows, the vehicle's position uncertainty grows outward in all directions."*

## 5. The Key Detail: Tuning the Uncertainty Parameter and Particle Behavior

The Gaussian-noise parameter of this motion model reflects the **uncertainty of the wheel odometry.** How you set it determines the spread radius of the particles right after a motion update — which in turn decides the **success or failure of the resampling step.**

### 1) Tuned too small (Underestimation)

- **Symptom** — the filter over-trusts the odometry. Even after a motion update, particles don't spread; they move as a single tight point.
- **Problem** — the moment any slip occurs in a corner, the true position (ground truth) escapes the particle distribution entirely. Then even after sensor matching and resampling, not a single particle survives near the answer, so the filter points somewhere completely wrong and **diverges.**

### 2) Tuned too large (Overestimation)

- **Symptom** — the filter distrusts the odometry. On every motion update, particles spread excessively into places they never went.
- **Problem** — with particles too scattered, a wide range shares the weight little by little at resampling. In segments where sensor matching can't decisively concentrate the weight, the particle centroid wobbles around, producing a **noisy output** that feeds unstable pose to the control stack.

### 3) The Sweet Spot

The ideal tuning spreads particles just enough to **barely enclose the 'maximum slip error range'** the car might experience. With an appropriate uncertainty parameter, particles contain the true answer while not scattering excessively. In this state, when the sensor recognizes an informative environment (a wall or a corner) and assigns weight, after resampling the particles cluster densely around the true position, giving a smooth trajectory that doesn't jump even at high speed.

In the demo below, adjust the uncertainty parameter yourself and observe the two extremes — particles too clustered (risk of divergence) and too scattered (noisy output) — and the sweet spot in between.

<iframe src="{{ site.baseurl }}/assets/img/posts/pf-motion-model/motion_model.html" title="Motion model — particle behavior vs. the uncertainty parameter" loading="lazy" style="width:100%;height:640px;border:1px solid #2a3550;border-radius:8px;"></iframe>

Compensating for error through parameter tuning is essential, of course, but fundamentally, **the more accurate the wheel odometry itself, the better.** With accurate base odometry you can keep the uncertainty parameter small in the first place, which prevents unnecessary particle spread and maximizes both compute efficiency and localization stability.

## Wrap-up

The particle filter's motion model is, in the end, **the process of admitting real-world uncertainty and cleverly spreading particles by as much as the odometry error.**

How these odometry-based, appropriately-spread particles meet the real LiDAR scan to earn weights and finally converge — and the optimization techniques that resolve the compute bottleneck in that process — is continued in [Particle Filter — Measurement Model]({{ site.baseurl }}/posts/pf-measurement-model-en/).

## References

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
