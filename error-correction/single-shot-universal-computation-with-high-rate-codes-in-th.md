---
title: "Single-shot universal computation with high-rate codes in the gigaquop regime"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37575"
summary: "arXiv:2612.37575v1 Announce Type: new Abstract: Quantum error correction is required for large-scale computation but comes with substantial overheads in both space and time. High-rate quantum low-dens"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37575v1 Announce Type: new Abstract: Quantum error correction is required for large-scale computation but comes with substantial overheads in both space and time. High-rate quantum low-density parity-check (qLDPC) codes reduce space overhead, but practical constructions for universal logic typically require O(d) syndrome extraction rounds per gate, where d is the code distance. Here, we use new finite instances of univariate quadracycle (UQ) codes to develop a high-rate fault-tolerant architecture supporting universal single-shot logic in which each required surgery and magic state injection may be performed in at most two syndrome extraction rounds. These new instances include codes with weight-12 checks and parameters [[210,24,15]], [[306,54,18]], and [[510,54,24]], with the [[306,54,18]] code obtaining a per-round memory error rate below 10^{-10} under circuit-level noise at a physical error rate of p=0.1%. For universal Clifford operations, we present path-graph surgery, a novel fast surgery technique well suited to single-shot codes, with which weight-one and weight-two logical Pauli measurements for the [[306,54,18]] code achieve error rates of lesssim 10^{-9} at p=0.1%. For non-Clifford gates, we construct single-shot magic state factories by concatenating the [[8,3,2]] color code with novel tricycle codes supporting intra- or inter-code logical CCZ circuits. Under exact simulation, these factories prepare logical CCZ states of infidelity sim 10^{-10} using physical T gates. These states are transferred to high-distance UQ codes via a dimension-jump CNOT and can then be directly injected into target high-rate UQ codes via three ZZ measurements implemented by path-graph surgery. We observe no failures in 10^9 simulation shots of one such ZZ measurement. Together, these results establish a practical route to fast universal quantum computation with high-rate codes.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37575) | 2026-12-23
