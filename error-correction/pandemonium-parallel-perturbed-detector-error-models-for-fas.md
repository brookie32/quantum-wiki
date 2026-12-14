---
title: "PanDEMonium: Parallel Perturbed Detector Error Models for Fast and Accurate Decoding in Quantum Error Correction"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17800"
summary: "arXiv:2612.17800v1 Announce Type: new Abstract: Quantum error correction needs a classical decoder that keeps pace with the hardware, so that errors do not accumulate while qubits wait for corrections"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.17800v1 Announce Type: new Abstract: Quantum error correction needs a classical decoder that keeps pace with the hardware, so that errors do not accumulate while qubits wait for corrections. Belief propagation (BP) decoders are fast, but on many codes they converge slowly or get trapped in cycles, and their accurate variants, Relay-BP and BP+OSD, fix this with serial work that lengthens decoding. This work presents PanDEMonium, which makes any BP-family decoder embarrassingly parallel: it runs K unmodified copies of the decoder, each initialized with its own seeded perturbation of the detector error model (DEM) priors, and returns the first correction that satisfies the syndrome. Across bivariate-bicycle, surface, and color codes, PanDEMonium reduces BP's mean iterations by 65% and its logical error rate from 7% to 3% per round, and it reduces the iterations of Relay-BP and BP+OSD by 47-65% and 64% at an equal or lower logical error rate (LER). It also speeds up GARI, which already races decoders in parallel, by 16% at a similar LER. These gains hold under iteration limits, at reduced precision, and on syndromes measured on IQM and Quantinuum quantum computers. PanDEMonium's code and data are available at https://github.com/positivetechnologylab/PanDEMonium.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17800) | 2026-12-14
