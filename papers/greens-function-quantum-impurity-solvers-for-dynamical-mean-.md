---
title: "Green's function quantum impurity solvers for dynamical mean-field theory on neutral-atom arrays with realistic noise"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35649"
summary: "arXiv:2612.35649v1 Announce Type: new Abstract: Quantum computers provide direct access to the real-time evolution of strongly correlated impurity models, allowing extraction of the Green's functions "
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35649v1 Announce Type: new Abstract: Quantum computers provide direct access to the real-time evolution of strongly correlated impurity models, allowing extraction of the Green's functions required by dynamical mean-field theory. On current quantum platforms, gate errors and finite sampling limit accuracy, raising the question of which Green's function solver is most robust. We compare two quantum impurity solvers: (i) Fourier transformation of the real-time Green's function and (ii) a subspace expansion using only overlaps between time-evolved states. We benchmark both with circuits compiled for a neutral-atom processor under realistic gate-level noise including atom loss and with finite shot statistics. As a material-specific test case, we consider the strongly correlated transition-metal oxide La{_2}CuO{_4}, whose nontrivial correlations are captured by a physically motivated single-orbital impurity model with few bath sites allowing exact reference solutions. After particle-number post-selection, sum-rule normalization and correction for noise-induced damping, both protocols reconstruct the insulating model's spectral function with errors below half the bath-discretization error, even above baseline gate-error levels. For the bath sizes and noise levels studied, accuracy is limited mainly by the Trotter step and finite time window rather than gate noise. The self-energy is harder to reconstruct. On the Matsubara axis, its error exceeds the bath-discretization error, and in a metallic test case, damping correction degrades the reconstruction. On the real-frequency axis, its error falls below half the discretization error only when applying the matrix pencil method to the real-time Green's function measured with protocol (i) over a sufficiently long time window. Accuracy is thus governed primarily by the time window and reconstruction method rather than the measurement circuit, calling for their joint optimization.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35649) | 2026-12-23
