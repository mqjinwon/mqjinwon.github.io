---
title: "Fault-Tolerant Quadruped Locomotion"
date: 2026-09-22
description: "RL locomotion that keeps a quadruped walking after one leg loses all actuation, with live or stale joint sensing."
thumb: "/assets/img/projects/fault-tolerant-locomotion.jpg"
links:
  paper: "https://drive.google.com/file/d/10NrF4_E2B6ElrlJkU_043L52fEDQXE7Q/preview"
  code: ""
  video: ""
---

## Overview

A quadruped on military rough terrain can lose a whole leg: all three joints stop producing torque. The joint encoders on that leg may still report live values (Sense-OK) or freeze at their last reading (Sense-Dead). This work tests whether mixing failures into ordinary RL training, with no failure curriculum, is enough to keep the robot walking.

Published in the Journal of the Military Robotics Society, Vol. 5, No. 4, 2026. Jinwon Kim, Chanwoo Park, and Jungbeom Lee (corresponding author).

## Method

- At each reset, one leg is disabled with probability 0.5, under Sense-OK or Sense-Dead.
- Three policies share the same rewards, terrain and commands:
  - **N-MLP**: an MLP trained on a healthy robot only.
  - **F-MLP**: the same MLP, trained with failure mixing.
  - **F-FAE**: failure mixing plus a history encoder. It classifies the fault (healthy, FL, FR, RL, RR) and modulates its latent with FiLM.
- The actor gets no failure flag. F-FAE infers the fault from 10 steps of proprioceptive history.
- Training runs in MuJoCo with mjlab, 2048 parallel environments, and PPO.

![Fig. 1 of the paper: training pipeline and F-FAE actor](/assets/img/projects/fault-tolerant-locomotion/fig1.png)
Fig. 1 of the paper. (a) N-MLP trains without failures; F-MLP and F-FAE share the failure-mixed training distribution. (b) The F-FAE encoder outputs an auxiliary latent, a latent feature and leg-fault probabilities. The fault probabilities FiLM-modulate the latent before the policy MLP.
{: .caption}

## Results

- At 0.5 m/s forward, failure mixing raises survival from 3.9% (Sense-OK) and 0.0% (Sense-Dead) to at least 96%.
- Across two more training seeds, F-MLP ranges from 71 to 73%. F-FAE stays at 95 to 98%.
- Under Sense-Dead, F-FAE improves the hard cases: slow forward from 86.3% to 100%, and yaw from 82.2% to 99.8%.
- The gain is mostly fall-free survival, not better tracking. Both failure-trained policies track nominal yaw worse than N-MLP, and the yaw-rate error under faults stays near 0.3 rad/s.

<div class="video-grid">
  <figure>
    <video src="/assets/video/fault-tolerant-locomotion/n_mlp_ok_fl.mp4" autoplay muted loop playsinline preload="metadata" aria-label="N-MLP falls after the front-left leg loses actuation"></video>
    <figcaption>N-MLP, Sense-OK</figcaption>
  </figure>
  <figure>
    <video src="/assets/video/fault-tolerant-locomotion/f_fae_ok_fl.mp4" autoplay muted loop playsinline preload="metadata" aria-label="F-FAE walks on three legs with live joint sensing"></video>
    <figcaption>F-FAE, Sense-OK</figcaption>
  </figure>
  <figure>
    <video src="/assets/video/fault-tolerant-locomotion/f_fae_dead_fl.mp4" autoplay muted loop playsinline preload="metadata" aria-label="F-FAE walks on three legs with frozen joint sensing"></video>
    <figcaption>F-FAE, Sense-Dead</figcaption>
  </figure>
</div>

Simulation, 0.5 m/s forward command. The front-left leg (red) has no actuation from the start of each clip.
{: .caption}

## Hardware

On FuRO, the front-left leg loses actuation while its joint sensing stays live (Sense-OK). DreamWaQ controls the healthy robot, and the controller switches to F-FAE after the cutoff. The robot keeps a short limp gait on flat indoor ground.

![FuRO walking on three legs after the front-left leg loses actuation](/assets/img/projects/fault-tolerant-locomotion.jpg)
FuRO after the front-left actuation cutoff
{: .caption}

Outdoor rough terrain and a hardware comparison with N-MLP are future work.
