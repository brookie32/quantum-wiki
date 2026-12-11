---
title: "Exact Quadratic Functional Boosting for IQP Circuit Born Machines"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17060"
summary: "arXiv:2612.17060v1 Announce Type: new Abstract: Instantaneous quantum polynomial-time (IQP) circuits can be trained classically and then sampled on quantum hardware, while certain families are conject"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.17060v1 Announce Type: new Abstract: Instantaneous quantum polynomial-time (IQP) circuits can be trained classically and then sampled on quantum hardware, while certain families are conjectured to be classically hard to sample. Shallow IQP circuits with hardware-native connectivity are therefore practical quantum circuit Born machines (QCBMs) for near-term processors, although a single shallow circuit often fails to model complex distributions. Ensembles of shallow circuits add expressivity without adding depth, but first-order Frank-Wolfe boosting is degenerate for the squared maximum mean discrepancy (MMD), since its linear minimization oracle is solved by a point mass. Here we show that the residual objective for a prescribed mixing weight has a closed form, because the squared MMD is exactly quadratic in distribution space. The resulting dual-MMD loss balances attraction to the data, repulsion from the current ensemble and a self-energy term that penalizes point-mass solutions. For IQP-QCBMs, every term reduces to classically estimable Pauli-Z moments, so training never samples the quantum circuit. On 20-qubit benchmarks, fully corrective ensembles of sparse shallow IQP-QCBMs reduce the exact total variation distance by up to 83% relative to compute-matched single-circuit baselines. On a 54-qubit quantum processor, the fully corrective ensemble keeps balanced mode coverage and nearly halves the mean Hamming distance to the nearest target mode relative to its first component. The residual objective is exact for any kernel, and classical training extends to any shift-invariant kernel and any circuit whose Pauli-Z moments can be estimated classically.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17060) | 2026-12-11
