---
title: "Calibrating Rydberg atom quantum simulator from many-body dynamics using diffusion transformer"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "tools"
tags: [tools, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.25270"
summary: "arXiv:2612.25270v1 Announce Type: cross Abstract: The interatomic distances of a programmable Rydberg atom array fix the interaction strengths in its many-body Hamiltonian, yet verifying them by imagi"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.25270v1 Announce Type: cross Abstract: The interatomic distances of a programmable Rydberg atom array fix the interaction strengths in its many-body Hamiltonian, yet verifying them by imaging becomes increasingly demanding as array size grows. Here we show that the geometry of a one-dimensional Rydberg atom chain can instead be read out from the many-body dynamics that the geometry itself generates. A conditional diffusion transformer (DiT) infers all nearest-neighbor bond lengths from site-resolved occupation time series following a quench from the all-ground state |mathbf{0}rangle, assuming only the known form of the Hamiltonian. The interaction strength C_6 is never supplied, even though training spans more than two orders of magnitude in C_6. A model trained on chains of L=3-7 recovers bond lengths for displacements as small as 0.5~mum (approx6% of the nominal lattice spacing), including multiple simultaneous defects. For single-defect tests, median absolute errors over distorted bonds at L=5,6,7 are 0.059, 0.069, 0.066~mum (weak) and 0.058, 0.301, 0.050~mum (intermediate). Temporal rotary positional embeddings (RoPE) and spatial attention with linear biases (ALiBi) enable inference at L=8-11 without retraining; at weak interactions the single-defect error rises from 0.069~mum at L=8 to 0.152~mum at L=11. Blockade-subspace leakage is crucial and distortion-dependent at weak and intermediate C_6 (where recovery is good) but strongly suppressed under strong blockade, where kinetically constrained dynamics become insensitive to bond length. Success and failure of the inference are thus set by how much geometric information the dynamics retain. These results identify the dynamical window between strong blockade and the interaction-free regime in which a neutral-atom array can calibrate its own geometry.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.25270) | 2026-12-17
