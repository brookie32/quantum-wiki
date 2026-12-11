---
title: "Analog Quantum Asynchronous Event-Based Graph Neural Network"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2606.11000"
summary: "arXiv:2606.11000v2 Announce Type: replace Abstract: Asynchronous, event-based graph neural networks (AEGNNs) have recently emerged as an efficient paradigm for processing the sparse and high-temporal-"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2606.11000v2 Announce Type: replace Abstract: Asynchronous, event-based graph neural networks (AEGNNs) have recently emerged as an efficient paradigm for processing the sparse and high-temporal-resolution data from event cameras. In this paper, we propose quantum analog AEGNN (QA-AEGNN), a novel framework to implement an AEGNN on a neutral-atom quantum computer. Neutral-atom quantum processors offer a programmable analog quantum computing platform based on controllable Rydberg-atom interactions. We map the streaming event data to an array of trapped neutral atoms, where each atom represents a graph node (event). The native Rydberg Hamiltonian of the quantum processor is programmed to mirror the message-passing computations of the AEGNN, with atomic qubit states serving as node feature embeddings and inter-atom interactions reflecting the spatio-temporal neighborhood of events. The duration of the quantum evolution is optimized jointly with a classical classifier operating over features extracted from quantum measurements. Our approach thus leverages the continuous Hamiltonian dynamics and massive parallelism of neutral-atom quantum systems. We evaluate QA-AEGNN on three tasks: a synthetic graph classification problem, and binary and multi-class classification on the N-MNIST event-camera dataset. Numerical results show that QA-AEGNN outperforms its classical counterpart, with preliminary tests pointing to a recovery of AEGNN performances, as increasing noise renders the system dynamics effectively classical. On the synthetic task, for instance, QA-AEGNN achieves a median test accuracy of 90% under realistic noise conditions, compared with 70% for the classical AEGNN.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2606.11000) | 2026-12-11
