---
title: "Improving Shot Efficiency of a Perceptron-inspired Quantum Neural Network"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26842"
summary: "arXiv:2612.26842v1 Announce Type: new Abstract: The output of a quantum neural network (QNN) is typically an expectation value estimated from a finite number of measurement repetitions, or shots, maki"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26842v1 Announce Type: new Abstract: The output of a quantum neural network (QNN) is typically an expectation value estimated from a finite number of measurement repetitions, or shots, making the required shot count a central practical cost. How this cost depends on the architecture has received far less attention than expressivity or trainability. We study it for perceptron-like QNNs that use the SWAP test to measure the similarity between an encoded input and trainable weights on a single auxiliary qubit. We show that their poor low-shot performance stems not from limited expressivity but from a built-in signal-to-noise problem: the measured probability never drops below one half, so weakly overlapping inputs, the typical case, land where shot noise is largest. We remove this bottleneck by entangling the input and weight states before readout, which unlocks the full output range, and by adding a structured circuit layer that exposes phase and population information the standard SWAP test discards. On spiral and Iris classification benchmarks, the modified architecture reaches the original's accuracy with up to two orders of magnitude fewer shots, and its best configurations match or exceed standard variational quantum circuits, at the cost of additional circuit depth. More broadly, our results show that shot efficiency can be built into QNN architectures and should be weighed alongside expressivity in their design.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26842) | 2026-12-17
