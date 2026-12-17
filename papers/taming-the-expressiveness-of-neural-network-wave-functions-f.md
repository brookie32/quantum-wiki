---
title: "Taming the expressiveness of neural-network wave functions for robust convergence to quantum many-body states"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2603.15853"
summary: "arXiv:2603.15853v3 Announce Type: replace-cross Abstract: In variational quantum Monte Carlo, trial wave functions are commonly optimized by clipped stochastic reconfiguration (SR) to minimize the mea"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2603.15853v3 Announce Type: replace-cross Abstract: In variational quantum Monte Carlo, trial wave functions are commonly optimized by clipped stochastic reconfiguration (SR) to minimize the mean local energy of finite samples. We show that expressive wave functions can exhibit a plateau-edge (PE) property: smooth plateaus bounded by narrow, low-probability edges that carry a large share of the kinetic energy and are easily missed by finite batches. Studying spin-frac{1}{2} fermions in a 2D harmonic trap with an attractive Poschl--Teller interaction between opposite spins, we construct an explicit PE trial state for two opposite-spin particles and prove that clipped SR can raise the exact energy at every step while every sampled local energy lies below the ground-state energy. For any fixed number of updates, the probability of this uphill drift approaches one as the initial edge width vanishes. On the same state, log-variance minimization avoids this energy excursion but can linger on a false plateau where sampled energies and variances misleadingly suggest convergence. For neural-network (NN) wave functions of N spin-balanced fermions, large initial weight scales s_I produce PE-like signatures - broad distributions of the sampled local-energy standard deviation S_L - and slow SR training by more than an order of magnitude. Adding decoupled weight decay to SR substantially accelerates convergence in this large-s_I regime, though it can slow training at small s_I, underscoring the importance of initialization. Finally, because a single stopping-criterion crossing is not always reproducible, we advocate evaluating frozen NN wave functions across multiple independently started sample sets to verify convergence and detect residual sampling artifacts.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2603.15853) | 2026-12-17
