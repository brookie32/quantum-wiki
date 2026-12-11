---
title: "Risk-Adaptive Higher-Order Correction for Finite-Shot Zero-Noise Extrapolation"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16391"
summary: "arXiv:2612.16391v1 Announce Type: cross Abstract: Under finite-shot conditions, zero-noise extrapolation (ZNE) may introduce model bias from omitted higher-order terms or amplify statistical variance "
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16391v1 Announce Type: cross Abstract: Under finite-shot conditions, zero-noise extrapolation (ZNE) may introduce model bias from omitted higher-order terms or amplify statistical variance at higher extrapolation orders. To balance model bias against statistical variance, we propose a region-adaptive higher-order correction method that adjusts a common weight for newly introduced terms using measurement data to improve intercept estimation. The bounded correction (Bounded) restricts the curvature correction weight to the unit interval, whereas Free correction allows any nonnegative weight. We use curvature correction from linear to quadratic extrapolation as the principal example and extend the risk formulation to higher-order fits. Under a Gaussian model with an exactly quadratic response and known covariance, the intercept mean squared error decomposes into a baseline variance and a scaled standardized curvature risk. We minimize maximum regret relative to class-specific oracle risks over a design interval of the squared curvature signal-to-noise ratio Gamma. For prespecified intervals, we derive sufficient conditions for strict risk dominance of Free over Bounded. Without independent range information, we construct the design interval by inverting an equal-tailed noncentral chi-squared test using current measurements. Gaussian risk calculations and finite-shot Pauli simulations show that the mean standardized risk of region-adaptive correction is comparable to or lower than that of optimal fixed ridge regression (Ridge) over the weak-curvature fixed design intervals examined. In the Gaussian model, Free reduces this mean risk relative to Ridge by 72.38% and 89.44% over two stronger-curvature design intervals. Using 75% confidence intervals for region selection, the excess standardized risk of Free over quadratic extrapolation decreases from about 8.7% to 0.5% as Gamma increases from 10 to 20.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16391) | 2026-12-11
