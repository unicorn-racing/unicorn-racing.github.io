---
title: "How to Use Dynamic Reconfigure for Tuning"
author: ukjin-choi
date: 2026-07-07 00:30:00 +0900
categories: [racing stack, environment]
tags: [simulation, rqt, dynamic-reconfigure, tuning]
image:
  path: /assets/img/posts/dynamic-reconfigure-tuning/hero-tuning.jpg
lang: en
lang_ref: dynamic-reconfigure-tuning
---

## 0. Before We Start — Nodes and Parameters

Two terms to cover before we tune in earnest.

- **Node**: one running chunk of a program. For example, the `speed_sector_tuner` we will adjust later is a node.
- **Parameter**: a setting the node holds — values like "how far ahead to look while driving" or "the joystick's top speed."
- **Dynamic Reconfigure**: a tool that changes these parameters in real time while driving, without stopping or restarting the car. The moment you change a value it takes effect, so you can iterate quickly: "drive a lap → tweak a value → drive again."

> The point: tuning = changing a node's parameters; Dynamic Reconfigure = the window that lets you do it live.
{: .prompt-tip }

## 1. Starting the Simulator and RQT

Enter the `unicorn` environment and start the simulator and RQT in separate terminals.

```bash
# terminal 1 — simulator
unicorn
ros2 launch stack_master race.launch.xml sim:=true map:=f
```

```bash
# terminal 2 — rqt (must be the same unicorn environment)
unicorn
rqt
```

The simulator:

![The simulator](/assets/img/posts/dynamic-reconfigure-tuning/sim-window.png)

RQT:

![RQT](/assets/img/posts/dynamic-reconfigure-tuning/rqt-window.png)

> **Caution**: launching RQT outside the `unicorn` environment (or from an unsourced terminal) gives it different DDS settings, so only some nodes — or none at all — will appear. Always start rqt in the same environment as the simulator.
{: .prompt-warning }

If you started RQT in the right environment but nothing shows, click **Plugins → Configuration → Dynamic Reconfigure** in the top menu.

![Plugins → Configuration → Dynamic Reconfigure](/assets/img/posts/dynamic-reconfigure-tuning/rqt-plugin-menu.png)

## 2. Live Tuning with RQT (speed_sector_tuner)

Normal driving:

<video controls autoplay loop muted playsinline width="100%" style="border-radius:8px;">
  <source src="{{ site.baseurl }}/assets/img/posts/dynamic-reconfigure-tuning/normal-run.mp4" type="video/mp4">
</video>

**Global_limit**: tuning the overall speed (0.5)

<video controls autoplay loop muted playsinline width="100%" style="border-radius:8px;">
  <source src="{{ site.baseurl }}/assets/img/posts/dynamic-reconfigure-tuning/global-limit-1.mp4" type="video/mp4">
</video>

<video controls autoplay loop muted playsinline width="100%" style="border-radius:8px;">
  <source src="{{ site.baseurl }}/assets/img/posts/dynamic-reconfigure-tuning/global-limit-2.mp4" type="video/mp4">
</video>

**Sector_scaling**: tuning per-sector speed (sector 1: 0.2)

<video controls autoplay loop muted playsinline width="100%" style="border-radius:8px;">
  <source src="{{ site.baseurl }}/assets/img/posts/dynamic-reconfigure-tuning/sector-scaling.mp4" type="video/mp4">
</video>

**Sector start & end**: tuning the sector ranges

![Sector 1 : 101 ~ 271](/assets/img/posts/dynamic-reconfigure-tuning/sector-range-1.png)
*Sector 1 : 101 ~ 271*

![Sector 1 : 150 ~ 271](/assets/img/posts/dynamic-reconfigure-tuning/sector-range-2.png)
*Sector 1 : 150 ~ 271*

### After Tuning — Saving the Values

Once you find values you like, check the `save_params` item in RQT (true). The current values are saved to file at that moment and persist the next time you start. (If you don't check it, the tuned values vanish the moment the car shuts down!)

![Checking save_params](/assets/img/posts/dynamic-reconfigure-tuning/save-params.png)

## 3. Recommended RQT Tuning Order

1. Drive one lap first and identify the problem → pushed wide in corners? floaty on the straight? braking too late?
2. Change the parameter the responsible node owns
3. One value at a time, 10–20% per step, then drive another lap
4. When satisfied, save with the `save_params` checkbox

> One value at a time, in small steps, driving after every change — that is the way. Change several at once and you cannot tell what got better or worse.
{: .prompt-tip }

## Wrap-up

This post covered tuning parameters in real time while driving, without restarting the car, using Dynamic Reconfigure — start rqt in the same `unicorn` environment as the simulator, adjust `speed_sector_tuner`'s Global_limit, Sector_scaling, and sector ranges, then persist them with `save_params`. For how to start the Sim in the first place, see [Basic Simulator Usage]({{ site.baseurl }}/posts/basic-simulator-usage-en/).
