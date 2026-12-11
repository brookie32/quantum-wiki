---
title: "Learning Target-Equivalent Noise Channels with Applications in Hamiltonian Simulation"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16668"
summary: "arXiv:2612.16668v1 Announce Type: new Abstract: Many quantum error mitigation (QEM) protocols rely on detailed knowledge of the underlying noise, but obtaining such information through complete noise-"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16668v1 Announce Type: new Abstract: Many quantum error mitigation (QEM) protocols rely on detailed knowledge of the underlying noise, but obtaining such information through complete noise-channel reconstruction can be costly. We introduce target-equivalent noise learning (TENL), a QEM framework that learns a sparse Pauli--Lindblad (SPL) model from noisy Pauli expectation values obtained from structure-matched Clifford circuits. This target-equivalent model reproduces the noisy expectation values of a target circuit without necessarily reconstructing the full and more complicated physical noise model. Under an angle-independent SPL noise assumption, we prove that exact agreement on the complete structure-matched Clifford circuit family extends to arbitrary rotation angles, including those yielding non-Clifford circuits. We further establish that target-equivalent models support common QEM protocols, including zero-noise extrapolation (ZNE) and probabilistic error cancellation (PEC) and perform well on actual noisy quantum circuits. Using nine connected qubits of a 13-qubit superconducting quantum processor, we experimentally demonstrate that TENL-assisted ZNE substantially reduces computational errors in finite-step Ising dynamics, while subsequent Trotter-error extrapolation further improves agreement with the continuous-time reference. For a ten-step circuit containing up to 180 native controlled-Z gates, TENL-assisted mitigation gives a zero-noise point estimate within 10^{-2} of the noiseless finite-N reference. Finite-shot numerical simulations on circuits with up to 64 qubits provide further evidence of the effectiveness of TENL at larger circuit sizes.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16668) | 2026-12-11
