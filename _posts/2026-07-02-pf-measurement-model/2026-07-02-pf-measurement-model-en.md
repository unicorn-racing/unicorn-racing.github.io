---
title: "Particle Filter Localization — Measurement Model"
authors: [hangyo-cho, jeongsang-ryu]
date: 2026-07-02 13:00:00 +0900
categories: [racing stack, state estimation]
tags: [localization, particle-filter, raycasting, amcl, measurement-model]
image:
  path: /assets/img/posts/pf-measurement-model/hero.png
lang: en
lang_ref: pf-measurement-model
math: true
---

In the previous [motion model]({{ site.baseurl }}/posts/pf-motion-model-en/), we spread particles over the map by as much as the odometry uncertainty. Now it's time to pick out, among the many scattered particles, *which one is actually at my position.* The tool for this is the **Measurement Model**, also called the **Sensor Model**.

If the motion model is the process of guessing *'roughly where have I come to?'*, the measurement model is the process of scoring *'how well does the scene in front of me match my guess?'* The measurement model predicts the **virtual scan** each particle would observe assuming it is at its own pose, and compares it to what the real robot observed. The more similar the two, the higher the probability that particle is the true position, so it gets a **high weight**; if they differ, the weight is cut. Only through this can the following resampling step let the particles near the true position survive and cluster.

So how do we implement this measurement model?

## 1. The Limit and Compute Bottleneck of Virtual-LiDAR Matching (Raycasting)

The most intuitive sensor model is **raycasting** — from each particle's virtual pose, shoot virtual rays toward the occupancy grid map and compute distances.

The raycasting we commonly use must scan grid cells one by one with **Bresenham** or **DDA** to find the walls, so it is very heavy.

- Number of particles: $M$ (e.g., 1000)
- Number of LiDAR rays: $N$ (e.g., 360 per channel)
- **Total cost: $O(M \times N)$ raytracing operations every loop**

This is incomparably heavier than a motion-model update. On a single CPU thread, securing real-time performance (at least 20 Hz) is nearly impossible.

### Why GPU Builds Are Emphasized on Jetson Orin

Fortunately, raycasting is **perfectly independent per particle and per ray** — an *embarrassingly parallel* structure. If you build with CUDA-based GPU acceleration on an embedded board with thousands of cores, like the NVIDIA Jetson Orin, you can process raycasting for thousands of particles simultaneously and dramatically raise the compute speed.

## 2. A Smart Alternative to Cut Computation: AMCL's Look-up Table (Likelihood Field)

What if your hardware is limited, or you must secure fast computation on CPU alone without a GPU? ROS's standard package **AMCL (Adaptive Monte Carlo Localization)** uses a completely different paradigm — the **Likelihood Field / Distance Transform** approach.

### The Core Idea: Don't Shoot Virtual Rays

Raycasting is heavy because of *'traversing inside the map to find walls.'* So, conversely, what if we **precompute, for every cell of the map, the distance to the nearest wall**?

- **Offline (precomputation)** — when loading the map, use a **Distance Transform** to bake a look-up table into memory holding, for each cell, the distance to the nearest wall.
- **Online (real-time)** — on each sensor update, no need to shoot virtual rays; just **project** the **end points** of the real scan onto the map relative to each particle's pose.
- **Weight matching** — read, in **$O(1)$**, how far the projected end-point cell is from a wall directly from the table, and compute the probability (weight).

| Criterion | Raycasting (our approach) | Likelihood Field (AMCL) |
|:---|:---|:---|
| Real-time cost | Very high (grid search) | **Very low** (coordinate projection + lookup) |
| Memory (RAM) | **Low** (only the base grid map) | Very high (precise distance-field table) |
| Hardware fit | Best for GPU parallel acceleration | Real-time on CPU multicore alone |
| Dynamic-obstacle robustness | Sees walls behind the map, fairly robust | Error grows when end points hit map-absent obstacles (opponents) |

## 3. Various Raycasting Techniques and Their Trade-offs

Virtual-LiDAR matching isn't only the Bresenham method of scanning cells one by one. Depending on hardware/memory constraints, various optimizations apply.

- **Bresenham / DDA** — inspects visited cells one by one. Needs no precomputation, only map data, but is compute-heavy and grid-resolution limited.
- **Ray Marching (Sphere Tracing)** — precomputes a distance-transform map once. At each position, jumps across empty space by the minimum distance to a wall, speeding up the search.
- **CDDT / PCDDT** — builds per-direction look-up tables, compressed. Queries two and interpolates, and prunes to reduce computation.
- **Giant LUT** — bakes results for all $x, y, \theta$ in advance. A single $O(1)$ lookup — the fastest — but the entries grow exponentially and consume enormous RAM.
- **Analytic (line segments)** — inspects a list of line segments directly without a grid. Exact precision regardless of grid resolution.

In the demo below, see how the various raycasting techniques find walls on a grid map and get a feel for each method's characteristics.

<iframe src="{{ site.baseurl }}/assets/img/posts/pf-measurement-model/raycasting.html" title="Raycasting techniques comparison demo" loading="lazy" style="width:100%;height:640px;border:1px solid #2a3550;border-radius:8px;"></iframe>

## 4. Weight Computation

Once you've built the virtual scan or read distances from the look-up table, it's time to compare with the real LiDAR scan and score. Plug the difference between each particle's virtual scan and the real scan into a **Gaussian** to get a probability.

$$
p(o_t \mid \bar{x}_t^i) = \frac{1}{\sigma\sqrt{2\pi}}\, e^{-\frac{(o_t - r^i)^2}{2\sigma^2}}
$$

Over multiple rays ($k$), multiply each ray's probability to get the particle's final weight.

$$
w^i \propto \prod_k \exp\!\left(-\frac{\left(z_k^{\text{obs}} - z_k^{\text{exp}}\right)^2}{2\sigma^2}\right)
$$

The meaning is simple: the **closer a particle's expected scan is to the real observation**, the **exponentially larger** the weight it receives.

In the demo below, see how the Gaussian score is assigned from the error between the expected distance and the real observation, and how the scores of multiple rays multiply into a single particle's final weight.

<iframe src="{{ site.baseurl }}/assets/img/posts/pf-measurement-model/sensor_model_score.html" title="Sensor model — measurement likelihood score demo" loading="lazy" style="width:100%;height:640px;border:1px solid #2a3550;border-radius:8px;"></iframe>

## 5. Resampling & Final Pose

Once weights are computed, perform **resampling** — keep high-scoring particles and discard low ones. Typically you sample uniformly at $1/M$ intervals over the cumulative-weight distribution. This way high-weight particles are naturally selected multiple times and replicated, while near-zero particles are culled.

After resampling, the surviving particles cluster densely around the real robot position. You then either pick the **most frequent particle position** or compute the **expectation of the whole distribution** to fix the robot's final estimated pose.

## Wrap-up

The measurement model is, in the end, the core process of evaluating many hypotheses from LiDAR data (weighting), distilling only the good ones (resampling), and deriving the final answer.

When designing a racing stack, you must go beyond just grabbing a famous algorithm and also account for **the hardware architecture and the limits of your compute budget.**

- If a powerful embedded GPU is available → it's advantageous to push a **raycasting-based stack that maximizes parallelism.**
- In a CPU-centric embedded setting → it's the smart choice to adopt the **distance-transform-based AMCL** that guarantees $O(1)$ computation, even at the cost of more memory.

## References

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
