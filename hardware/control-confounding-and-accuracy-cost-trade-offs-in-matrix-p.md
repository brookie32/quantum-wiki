---
title: "Control Confounding and Accuracy-Cost Trade-offs in Matrix Product State Simulation of Classically Trained IQP Generative Models"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.32103"
summary: "arXiv:2612.32103v1 Announce Type: new Abstract: Instantaneous Quantum Polynomial-time (IQP) Born machines can be trained classically via correlation losses before quantum-hardware sampling. Assessing "
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.32103v1 Announce Type: new Abstract: Instantaneous Quantum Polynomial-time (IQP) Born machines can be trained classically via correlation losses before quantum-hardware sampling. Assessing whether trained states admit compact classical approximations is often obscured because tensor-network benchmarks conflate final-state entanglement, sequential gate contraction, and control design. We evaluate IQP circuits with up to four-body couplings trained on two-dimensional ferromagnetic Ising distributions using gate-by-gate Matrix Product State contraction, direct Tensor-Train Singular Value Decomposition (TT-SVD) on finer bond grids, all-cut Schmidt spectra, and causal ablations. On coarse bond grids, sequential contraction pushes trained and shuffled circuits to the full-rank cap, producing indistinguishable runtimes. Direct TT-SVD of the exact final statevector resolves this artifact: trained states saturate numerical Schmidt rank yet exhibit faster singular-value decay and lower, though still exponentially growing, approximate ranks than weight-stratified controls, though higher ranks than the phase-free target state |sqrt{P_{Ising}}rangle. The gap to the controls is consistent with global shuffling moving initialization angles near pi/4 onto multi-qubit gates and with higher-order angles co-adapting to pairwise couplings; the gap to the target is consistent with residual fit error and IQP phases. CNOT ladders compound gate-by-gate truncation errors. Exact fast Walsh-Hadamard evaluation remains feasible for n le 20, and exact pairwise Boltzmann fits beat every trained IQP model.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.32103) | 2026-12-22
