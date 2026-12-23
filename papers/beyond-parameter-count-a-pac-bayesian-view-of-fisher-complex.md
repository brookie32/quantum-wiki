---
title: "Beyond Parameter Count: A PAC-Bayesian View of Fisher Complexity and Generalization in Quantum Policies and Value Functions"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2607.06230"
summary: "arXiv:2607.06230v2 Announce Type: replace Abstract: Parameterized quantum circuits (PQCs) are increasingly used as policies and value functions in quantum reinforcement learning (QRL), yet evaluations"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2607.06230v2 Announce Type: replace Abstract: Parameterized quantum circuits (PQCs) are increasingly used as policies and value functions in quantum reinforcement learning (QRL), yet evaluations mostly report average return, leaving open when and why a quantum policy generalizes. We give a PAC-Bayesian answer: a generalization bound for stochastic quantum policies whose complexity term is not the number of circuit parameters but the log-determinant complexity of the circuit's Fisher geometry, which the circuit's structure (entangling connectivity, readout locality, data re-uploading) sets at a fixed parameter count. In a controlled setting that fixes the trainable rotations, the encoding and the readout and varies only the entangling connectivity, the train-to-test gap grows with this complexity at fixed parameter count, while parameter count is the weakest predictor. Connectivity acts through the complexity: unentangled circuits that see every input feature (data re-uploading, global readout) reach equally large complexity and gaps, and once the complexity is controlled the entangling power carries no further information. The bound is a ranking certificate, not a non-vacuous one: at fixed parameter count it separates circuits whose Fisher complexity differs widely, even with posteriors optimized per circuit, which a parameter-counting bound cannot do; it does not order every pair of circuits and does not single out entanglement. The mechanism holds in supervised classification at 4-16 qubits on synthetic and real data, in reward-only contextual bandits with two and four actions, in multi-step value-function generalization, and on an IBM Heron processor; in end-to-end multi-step policy learning the effect is significant but the ordering is only partially resolved. Quantum-policy design is thus a complexity-generalization trade-off, in which entangling connectivity is one of the structural choices that set the complexity.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2607.06230) | 2026-12-22
