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

_With [Prof. Elizabeth Qian](https://www.elizabethqian.com/) · Georgia Tech · 2024–present_

Bayesian smoothing estimates the state of a dynamical system over a time window from noisy observations, and sampling its posterior with Markov chain Monte Carlo (MCMC) requires many runs of the underlying physics simulation. For large-scale simulations, this cost quickly becomes prohibitive. This project develops an inference-oriented reduced-order modeling approach that reduces the computational cost of Bayesian posterior sampling for large-scale physics simulations.

- On a nonlinear Burgers' equation benchmark, posterior inference time drops from 5.2 hours with full-order MCMC to under 1 minute (about 400× faster), while matching accuracy at about 10<sup>−4</sup> relative error.
- The end-to-end pipeline (PDE solvers, surrogate construction and MCMC sampling) is implemented in JAX, PyTorch and NumPyro.

**Paper:** manuscript in preparation.

**Talks:**

- [SIAM Conference on Mathematics of Data Science (MDS26)](https://www.siam.org/conferences-events/siam-conferences/mds26/), Salt Lake City, Nov. 2026 (minisymposium talk)
- [Maths4DL Summer School](https://maths4dl.github.io/summerSchool/), University of Cambridge, Aug. 2026
- [Young Mathematicians in Model Order Reduction](https://seminar.math.vt.edu/ymmor/), Virginia Tech, May 2026

---
