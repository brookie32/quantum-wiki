---
title: "A Self-Reduction for LWE and Improved Reductions for SLWE"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3608"
summary: "In this work, we investigate self-reduction for LWE and reductions in both directions between LWE and its quantum analogue S|LWE⟩. Let LWE𝑛,𝑞,𝑚,𝜎 be an LWE instance with dimension 𝑛, modulus 𝑞, gaussi"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

In this work, we investigate self-reduction for LWE and reductions in both directions between LWE and its quantum analogue S|LWE⟩. Let LWE𝑛,𝑞,𝑚,𝜎 be an LWE instance with dimension 𝑛, modulus 𝑞, gaussian error width 𝜎, and number of samples 𝑚. We show that, at 𝑞 ≍ 𝑛^5, a LWE solver using 1.15𝑛 samples of width 𝑛^0.60 solves LWE with 2.18𝑛 samples of width 𝑛^0.85. To our knowledge this is the first LWE self-reduction that narrows the width by a polynomial factor at fixed dimension and modulus; it also improves upon Regev’s worst-case reduction for LWE solvers that require a smaller number of samples. We further give a reduction from LWE to S|LWE⟩ that improves the noise rate from 𝑂(𝑛^−7/2) to Θ(𝑛^−1) at 𝑞 ≍ 𝑛^2. In the reverse direction, we give a reduction from S|LWE⟩𝑛,𝑞,𝑚,𝑟 to LWE𝑚−𝑛,𝑞,𝑚,𝑞/(√2𝑟) and another that reduces the error width by a factor of (ln 𝑛)^1/4, which is optimal within our framework.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3608) | 2026-12-24
