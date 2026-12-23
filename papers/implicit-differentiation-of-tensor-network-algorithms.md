---
title: "Implicit differentiation of tensor network algorithms"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2607.15030"
summary: "arXiv:2607.15030v2 Announce Type: replace Abstract: The current leading approach to the variational optimization of projected entangled-pair states (PEPS) is based on automatic differentiation, which "
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2607.15030v2 Announce Type: replace Abstract: The current leading approach to the variational optimization of projected entangled-pair states (PEPS) is based on automatic differentiation, which allows for a convenient evaluation of the energy gradient with respect to the local variational degrees of freedom. However, evaluating the energy gradient not only remains a major computational bottleneck of the optimization procedure, but also suffers from frequent numerical instabilities. In this work, we adopt recent advances in implicit differentiation techniques to address these challenges in PEPS optimization. By reformulating the core step of the gradient computation in terms of a single characteristic equation for the contraction environment, we obtain a significant speedup over fixed-point differentiation, resolving this efficiency bottleneck of PEPS optimization. By choosing a suitable parametrization of this characteristic equation based on the intrinsic symmetries of the contraction environment, we can directly remove instabilities from the global gradient computation that would otherwise arise from the derivatives of subroutines of the contraction algorithm. Finally, we demonstrate how this approach drastically simplifies the practical implementation of stable gradient-based PEPS optimization.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2607.15030) | 2026-12-23
