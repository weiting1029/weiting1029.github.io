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

**Keywords:** Bayesian inference \| Reduced-Order Modeling \| Data Assimilation

We consider the Bayesian smoothing problem of inferring the initial condition of a nonlinear dynamical system from noisy measurements collected after the initial time. Sampling-based inference tools such as MCMC for this problem require repeated forward simulations for different initial conditions, making inference intractable for high-dimensional dynamical systems due to the compounding challenges of the high number of samples required to characterize the high-dimensional posterior (the curse of dimensionality) and the expense of the high-dimensional forward simulation. Likelihood-informed subspace (LIS) dimension reduction approaches mitigate the curse of dimensionality by inferring a reduced representation of the unknown parameter in a low-dimensional subspace spanned by directions that are most informed (relative to their prior uncertainty) by the data. However, dimension reduction approaches alone still require evaluations of the expensive high-dimensional forward model for parameter samples taken from the low-dimensional LIS.

To further reduce costs and enable inference for large-scale nonlinear dynamical systems, we propose an _inference-oriented_ projection-based model reduction approach that uses the LIS to obtain a low-dimensional dynamical system that enables cheap approximation of the high-dimensional forward model. Numerical experiments on a Burgers' equation smoothing problem demonstrate that our proposed approach reduces posterior sampling wall time by an order of magnitude relative to dimension reduction alone, with order-of-magnitude lower error than state-of-the-art POD-based reduced models.

- On a nonlinear Burgers' equation benchmark, posterior inference time drops from 5.2 hours with full-order MCMC to under 1 minute (about 400× faster), while matching accuracy at about 10<sup>−4</sup> relative error.
- The end-to-end pipeline (PDE solvers, surrogate construction and MCMC sampling) is implemented in JAX, PyTorch and NumPyro.

**Paper:** manuscript in preparation.

**Talks:**

- [SIAM Conference on Mathematics of Data Science (MDS26)](https://www.siam.org/conferences-events/siam-conferences/mds26/), Salt Lake City, Nov. 2026 (minisymposium talk)
- [Maths4DL Summer School](https://maths4dl.github.io/summerSchool/), University of Cambridge, Aug. 2026
- [Young Mathematicians in Model Order Reduction](https://seminar.math.vt.edu/ymmor/), Virginia Tech, May 2026

---
