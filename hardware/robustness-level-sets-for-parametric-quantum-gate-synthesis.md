---
title: "Robustness Level Sets for Parametric Quantum Gate Synthesis"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.34826"
summary: "arXiv:2612.34826v1 Announce Type: new Abstract: A robust pulse is traditionally obtained by optimizing the fidelity of one target gate at a time, each gate on its own landscape. The pulses of a gate f"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.34826v1 Announce Type: new Abstract: A robust pulse is traditionally obtained by optimizing the fidelity of one target gate at a time, each gate on its own landscape. The pulses of a gate family are then unrelated to one another, and the continuity between neighbouring gates is under-exploited. To capture this intrinsic continuity, we propose the target-independent quantum control robustness landscape (QCRL), which is defined from the lowest-order terms of the Magnus expansion of the error propagator in the toggling frame. Robust controls of every parametric gate lie on the same level set of this landscape, which is locally a smooth submanifold of dimension p-r for p control parameters and r independent constraints. Traversing the level set produces the family, which is the essence of the proposed algorithm, robustness-invariant pulse variation (RIPV). It is a predictor-corrector continuation that varies one optimized seed pulse along the submanifold while holding the r constraints, the dimensionless components of these lowest-order Magnus terms, at zero to within 10^{-10}. For R_x(heta) under quasistatic detuning noise, a single sweep along the level set spans the full family at first order and at first-plus-second order in the noise strength. Every pulse keeps an average gate fidelity above 0.999, computed by exact propagation, up to detunings of 4.7% and 10.5% of the peak control amplitude. The same construction yields a dual-control family robust to three-axis noise. By shifting from optimizing target-dependent fidelity to maintaining target-independent robustness, we unify the synthesis of robust gate families into a single geometric traversal.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.34826) | 2026-12-22
