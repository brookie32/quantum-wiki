---
title: "A Linear-Loss Reduction from Self-Target Problems to MLWE and better parameter condition"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3637"
summary: "In the standardization and concrete parameter selection of lattice-based Fiat–Shamir signatures—such as ML-DSA (Dilithium), HAETAE, Gärtner's schemes, and Shuttle—security analyses routinely treat sel"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

In the standardization and concrete parameter selection of lattice-based Fiat–Shamir signatures—such as ML-DSA (Dilithium), HAETAE, Gärtner's schemes, and Shuttle—security analyses routinely treat self-target assumptions (SelfTargetMSIS and BimodalSelfTargetMSIS) as asymptotically equivalent to MSIS and Module-LWE (MLWE). However, this asymptotic viewpoint obscures a severe concrete security gap: both the classical forking lemma and existing quantum random-oracle model (QROM) reductions incur a quadratic loss in the adversary's success probability, calling into question whether current parameter-selection methodologies overestimate provable security. In this work, we show that this quadratic loss is not inherent in the QROM, and eliminate the need for self-target assumptions by giving linear-loss reductions directly to decisional MLWE. First, we unify both assumptions as special cases of Generalized-SelfTargetMSIS and reduce its Euclidean variant to MLWE, directly covering HAETAE, Gärtner's schemes, and Shuttle. Second, by exploiting the algebraic structure of Dilithium's verification algorithm, we reduce existential unforgeability under no-message attacks (EUF-NMA) for Dilithium-2 directly to MLWE. At the core of both proofs, we employ a two-sided random rotation—requiring at most three coherent response calls in expectation—to achieve a linear-loss reduction from tagged chosen-coordinate binding (Tagged-CCB) to Collapse. For fixed Gaussian width σ, a modulus-to-radius ratio q/B = O(1) suffices for our Fourier compensation step from Euclidean Collapse to MLWE, allowing greater flexibility in parameter selection.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3637) | 2026-12-25
