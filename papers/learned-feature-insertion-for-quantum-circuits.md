---
title: "Learned Feature Insertion for Quantum Circuits"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.07554"
summary: "arXiv:2612.07554v1 Announce Type: new Abstract: A classical multilayer perceptron (MLP) was trained across synthetic classification tasks to propose quantum data encoding circuits. At each step, the M"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.07554v1 Announce Type: new Abstract: A classical multilayer perceptron (MLP) was trained across synthetic classification tasks to propose quantum data encoding circuits. At each step, the MLP used feature descriptors and a summary of the partial circuit to sample an unused feature, an encoding block, a placement, and discrete rotation weights. Class probabilities were obtained from a calibrated quantum readout. On 16 tasks with signal, the learned policy reduced evaluation binary cross-entropy (BCE) by 0.0246 relative to random construction. Both methods used four qubits, a budget of 16 logical operations, and 16 complete proposals per task. With a single proposal, BCE was reduced by 0.0193 (95% confidence interval [0.0050, 0.0368]). The trained policy also achieved lower loss than the untrained policy and the control with permuted feature descriptors. Training on a larger, more varied set of tasks reduced BCE relative to the earlier policy by 0.0052 on 36 tasks within the training conditions and by 0.0065 on 60 tasks with prescribed shifts within the same generating library. On the sixty shifted tasks, the learned policy achieved a BCE 0.0309 lower than random construction with one proposal (95% confidence interval [0.0204, 0.0423]). All evaluations were performed in ideal statevector simulation.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.07554) | 2026-12-07
