---
title: "Holographic Quantum Recurrent Neural Networks for Single-Shot Generative Modeling"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.18058"
summary: "arXiv:2612.18058v1 Announce Type: new Abstract: We introduce the holographic quantum recurrent neural network (HQRNN), a parameterized quantum circuit architecture for generative modeling and sequenti"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.18058v1 Announce Type: new Abstract: We introduce the holographic quantum recurrent neural network (HQRNN), a parameterized quantum circuit architecture for generative modeling and sequential forecasting. The HQRNN partitions qubits into data and hidden registers coupled via cross-register Ising-ZZ interactions. Partial measurement of the data register induces a non-unitary update of the unmeasured hidden register, establishing an intrinsic recurrent memory mechanism even without explicit time-encoding or measurement-feedback loops. Such an architecture enables modeling a classically intractable probability distribution even in a short-depth limit. In noiseless simulation, the HQRNN attains the best balance between novelty and coverage of the data distribution among six classical generative models with matched parameter budgets. Trained on real IBM hardware, it generates human-recognizable, downsampled MNIST images of the digits 0 and 1 using only 14 qubits, without any classical post-processing. We further extend our model to time-series forecasting by encoding binary representations of the rates of change into computational basis states. Such an encoding enables single-shot inference: with a depth-1 circuit of only 78 trainable parameters, the HQRNN attains the highest total return and directional accuracy on two financial time series among classical statistical baselines.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.18058) | 2026-12-14
