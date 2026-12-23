---
title: "Hamiltonian-blind forecasting of quantum many-body observables with an in-context transformer propagator"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37092"
summary: "arXiv:2612.37092v1 Announce Type: new Abstract: Machine-learning forecasters of quantum many-body dynamics are usually trained and tested on a single Hamiltonian, and in that setting it was found that"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37092v1 Announce Type: new Abstract: Machine-learning forecasters of quantum many-body dynamics are usually trained and tested on a single Hamiltonian, and in that setting it was found that a linear map from past to future observables is as accurate as a transformer. We study a setting in which this simplicity is lost: the Hamiltonian, its couplings and its interaction graph are unknown and change from one input to the next, while the forecaster sees only a short window, the context, of one- and two-qubit expectation values of the system it must predict. We introduce the Hamiltonian-blind in-context propagator (HaBICoP), a hybrid model in which a permutation-equivariant space-time transformer reads the context and builds a norm-preserving linear generator that propagates a learned latent state. On ten-qubit transverse-field Ising models on random graphs with unseen couplings, HaBICoP keeps the relative error of single-qubit expectations below 50% for 12-42 time steps, against 4-5 steps for dynamic mode decomposition (DMD), a linear predictor identified from the same context. Furthermore, a single HaBICoP model trained on six Hamiltonian families outperforms DMD on all of them without being told the family, and the same architecture forecasts open systems with unknown dissipation rates. Finally, we observe that in closed systems no forecaster, linear or learned, predicts two-qubit correlators point by point for more than a few steps; we argue that the obstacle is the reconstruction of the hidden quantum state rather than the identification of the Hamiltonian, and that models learning the state from the context are the way forward.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37092) | 2026-12-23
