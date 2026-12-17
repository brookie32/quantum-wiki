---
title: "Learning Quantum Dot Arrays From Sets of Charge Stability Diagrams"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.26880"
summary: "arXiv:2612.26880v1 Announce Type: new Abstract: Tuning arrays of gate-defined quantum dots is a high-dimensional optimisation problem that needs to be accelerated before a semiconductor quantum proces"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.26880v1 Announce Type: new Abstract: Tuning arrays of gate-defined quantum dots is a high-dimensional optimisation problem that needs to be accelerated before a semiconductor quantum processor can operate at scale. Automated tuning so far analyses one charge stability diagram (CSD) at a time, usually sequentially extracting information from isolated double dot voltage sweeps. Additional dots besides the chosen pair add and bend transition lines, so that the CSDs of pairs of dots on one device are correlated. Our model uses these correlations by reading a set of CSDs (of one multi-dot device), each labelled with the two gates it sweeps and the corresponding voltage window. It predicts the charging energies, lever arms and tunnel couplings of all dots in one forward pass. The model is trained on simulated CSDs, with the constant-interaction model plus tunnelling, finite temperature and a charge sensor, and tested on newly simulated devices. It predicts charging energies and lever arms with R^2ge0.96 and nearest-neighbour tunnel couplings, read from the curvature of the transitions, with R^2ge0.92. In addition, by training a network on three-dot sub-systems, we reconstruct a five-dot array without retraining by tiling it with overlapping patches. The predictions stay useful under charge noise on the sensor dot, and with just 11% of the pixels measured. Virtual gates built from the predicted lever arms reduce the median line tilt from 15^irc to 0.5^irc. This is a first step toward learned, global tuning of large spin-qubit arrays.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.26880) | 2026-12-17
