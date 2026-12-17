---
layout: page
title: research
permalink: /research/
nav: true
nav_order: 3
---

<!--
One section per project, newest first. To add a project, copy a section
(from its "##" heading down to the "---" line) and edit it.
-->

## Inference-Oriented Model Reduction for Nonlinear Bayesian Smoothing Problems

In collaboration with [Prof. Elizabeth Qian](https://www.elizabethqian.com/) 

**Keywords:** Bayesian Inference · Reduced-Order Modeling · Data Assimilation

We consider the Bayesian smoothing problem of inferring the initial condition of a nonlinear dynamical system from noisy measurements collected after the initial time. Sampling-based inference tools such as MCMC for this problem require repeated forward simulations for different initial conditions, making inference intractable for high-dimensional dynamical systems due to the compounding challenges of the high number of samples required to characterize the high-dimensional posterior (the curse of dimensionality) and the expense of the high-dimensional forward simulation. 

Likelihood-informed subspace (LIS) dimension reduction approaches mitigate the curse of dimensionality by inferring a reduced representation of the unknown parameter in a low-dimensional subspace spanned by directions that are most informed (relative to their prior uncertainty) by the data. 

To further reduce costs and enable inference for large-scale nonlinear dynamical systems, we propose an **inference-oriented  model reduction** approach that uses the LIS to obtain a low-dimensional dynamical system that enables cheap approximation of the high-dimensional forward model.

**Paper:** manuscript in preparation.

**Talks:**

- [SIAM Conference on Mathematics of Data Science (MDS26)](https://www.siam.org/conferences-events/siam-conferences/mds26/), Salt Lake City, Nov. 2026 (minisymposium talk)
- [Maths4DL Summer School](https://maths4dl.github.io/summerSchool/), University of Cambridge, Aug. 2026
- [Young Mathematicians in Model Order Reduction](https://seminar.math.vt.edu/ymmor/), Virginia Tech, May 2026

---

## An Enhanced Generalised Emulation Framework for the Lorenz-96 Inverse Problem

M.Sc. dissertation,  supervised by [Prof. Geoff Nicholls](https://www.stats.ox.ac.uk/~nicholls/), University of Oxford

**Keywords:** Bayesian Inference · Ensemble Kalman Methods · Reduced-Order Modeling 

This project proposes a hybrid emulator that combines physics-based multiscale modeling with Gaussian process surrogates to accelerate MCMC posterior inference in the Lorenz-96 model, a high-dimensional chaotic atmospheric model. The emulator is trained within a Calibrate–Emulate–Sample pipeline, using an ensemble Kalman sampler to generate its training data. On Lorenz-96, the hybrid emulator outperforms a purely data-driven Gaussian process emulator.

---
