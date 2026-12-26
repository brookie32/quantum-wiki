---
title: "Wavelet Scattering Transform for Correlation Power Analysis of ML-KEM Pair-Pointwise Multiplication under Temporal Countermeasures"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3601"
summary: "Correlation power analysis (CPA) recovers the secret coefficients of the ML- KEM pair-pointwise multiplication, but it needs aligned traces, which random delays and clock jitter break. We use the wave"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Correlation power analysis (CPA) recovers the secret coefficients of the ML- KEM pair-pointwise multiplication, but it needs aligned traces, which random delays and clock jitter break. We use the wavelet scattering transform (WST) as a non-profiled preprocessing before CPA. The WST is invariant to time shifts up to an averaging scale and stable under small deformations, the two effects these countermeasures add. On public Cortex-M4 traces of one pair-pointwise multiplication, under simulated random delays and clock jitter, the WST restores CPA: under a delay the attack works once the averaging scale reaches the delay amplitude, and under jitter the averaging alone suffices. Higher scattering orders widen the working region and lower the number of traces. As desynchronization also removes the time window that non-profiled CPA uses to drop its false candidates, we add a decision rule that uses only public values to keep the correct pair. Against realignment and spectral baselines, the WST is the only one that survives clock jitter.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3601) | 2026-12-24
