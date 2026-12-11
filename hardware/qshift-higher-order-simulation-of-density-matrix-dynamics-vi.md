---
title: "qSHIFT^+: Higher-Order Simulation of Density-Matrix Dynamics via Signed Ensembles"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16733"
summary: "arXiv:2612.16733v1 Announce Type: new Abstract: Simulating density-matrix dynamics is an important building block for early fault-tolerant quantum algorithms. This regime calls for accurate estimation"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16733v1 Announce Type: new Abstract: Simulating density-matrix dynamics is an important building block for early fault-tolerant quantum algorithms. This regime calls for accurate estimation with limited circuit depths and qubit counts while keeping sampling costs manageable. Here, we propose qSHIFT^{+}, an auxiliary-gate sampling protocol for higher-order simulation of density-matrix dynamics using signed ensembles. qSHIFT^{+} achieves higher-order precision by matching the Taylor expansion of the ideal dynamics using signed sampling weights, which can lead to a sign problem. Auxiliary gates enable us to adjust the sampling weights and balance circuit length against sampling cost. We prove that a number of auxiliary gates cubic in the matching order suffices to bound the signed-sampling overhead by a constant. For a fixed Hamiltonian and evolution time, the gate complexity per circuit scales polylogarithmically with the inverse bias tolerance. For observables with norm at most one, the sampling complexity scales quadratically with the inverse statistical tolerance. Neither bound depends explicitly on the number of Hamiltonian terms. Sampling weights are computed by solving a Hamiltonian-independent linear system whose dimension equals the matching order, while the quantum circuits require neither ancillary qubits nor controlled operations. By making the resource demands of accurate dynamics estimation explicit, qSHIFT^{+} opens a route to incorporating this primitive into early fault-tolerant quantum algorithms.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16733) | 2026-12-11
