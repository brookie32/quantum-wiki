---
title: "Distributionally Robust Quantum Kernel Learning under Finite-Shot Measurements"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.07891"
summary: "arXiv:2612.07891v1 Announce Type: cross Abstract: Robust visual recognition under distribution shift remains challenging, particularly when learning relies on quantum kernels whose acquisition is comp"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.07891v1 Announce Type: cross Abstract: Robust visual recognition under distribution shift remains challenging, particularly when learning relies on quantum kernels whose acquisition is computationally expensive and subject to finite-shot measurement uncertainty. We introduce Distributionally Robust Quantum Kernel Learning (DRQKL), a framework integrating quantum fidelity kernels, positive-semidefinite (PSD)-stabilized Nystrom approximation, and Pearson hi^2-distributionally robust support vector machines (SVMs). The resulting classifier admits an exact convex conic formulation, while the low-rank construction reduces the number of distinct training fidelity queries from Theta(n^2) to O(nm) for mll n landmarks. We establish an ambiguity-radius-dependent stability bound in the centered kernel spectral norm and characterize landmark approximation through the Hilbert--Schmidt geometry of quantum states. Building on these results, we derive high-probability finite-shot and end-to-end guarantees that explicitly separate landmark approximation, ridge regularization bias, quantum measurement uncertainty, and numerical optimization error. We investigate the robustness--measurement trade-off across four binary visual recognition benchmarks, including breast-ultrasound and chest-radiograph classification, under controlled subpopulation mixture shifts. Our analysis provides a principled connection between distributional robustness, quantum-kernel geometry, and measurement efficiency, with guarantees on the robust training objective rather than arbitrary out-of-distribution generalization.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.07891) | 2026-12-07
