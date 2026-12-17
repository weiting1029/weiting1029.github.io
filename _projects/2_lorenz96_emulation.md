---
layout: page
title: An Enhanced Generalised Emulation Framework for the Lorenz-96 Inverse Problem
description: A hybrid emulator that combines physics-based multiscale modeling with Gaussian process surrogates to accelerate MCMC inference in the chaotic Lorenz-96 model.
# img: assets/img/projects/lorenz96.png   # optional card image
importance: 2
label: M.Sc. dissertation · University of Oxford, 2022
previous_work: true # listed under "Earlier research"
card_meta:
  - prefix: Supervised by
    text: Prof. Geoff Nicholls
    url: https://www.stats.ox.ac.uk/~nicholls/
category: Reduced-Order Modeling for Bayesian Inverse Problems
permalink: /research/lorenz96-emulation/
---

M.Sc. dissertation, supervised by [Prof. Geoff Nicholls](https://www.stats.ox.ac.uk/~nicholls/)
{: .project-meta}

This project proposes a hybrid emulator that combines physics-based multiscale modeling with Gaussian process surrogates to accelerate MCMC posterior inference in the Lorenz-96 model, a high-dimensional chaotic atmospheric model. The emulator is trained within a Calibrate–Emulate–Sample pipeline, using an ensemble Kalman sampler to generate its training data. On Lorenz-96, the hybrid emulator outperforms a purely data-driven Gaussian process emulator.

**Keywords:** Bayesian Inference · Ensemble Kalman Methods · Reduced-Order Modeling
