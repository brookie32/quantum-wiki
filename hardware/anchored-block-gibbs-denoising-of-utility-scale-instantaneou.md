---
title: "Anchored Block Gibbs Denoising of Utility-Scale Instantaneous Quantum Polynomial Circuits"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17940"
summary: "arXiv:2612.17940v1 Announce Type: new Abstract: Classically trained Instantaneous Quantum Polynomial (IQP) Quantum Circuit Born Machines (QCBMs) are scalable to large qubit counts during training, but"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.17940v1 Announce Type: new Abstract: Classically trained Instantaneous Quantum Polynomial (IQP) Quantum Circuit Born Machines (QCBMs) are scalable to large qubit counts during training, but hardware noise corrupts sampled bitstrings on noisy quantum processors, with standard expectation value and readout noise mitigators failing to effectively recover clean multi-qubit samples. This work introduces Anchored Block Gibbs (ABG) denoising, a training-free post-processing methodology that projects noisy Quantum Processing Unit (QPU) bitstrings onto a block factorized Boltzmann distribution while matching classically tractable IQP moments. For block size |b|, exact 2^{|b|} intra-block marginalization is performed to accelerate Markov Chain Monte Carlo (MCMC) mixing, while a closed-form least squares depolarizing estimator (hat{alpha}_{LS}) adaptively anchors the surrogate to empirical QPU block marginals. Experiments were run on ibm_fez, scaling from 25 to 150 qubits and up to 1320 CZ gates, achieving up to 4.3imes lower 6-qubit marginal total variation distance (TVD), up to 8imes faster block sampling runtime, and up to 117imes lower MMD^2 on trained IQP QCBMs.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17940) | 2026-12-14
