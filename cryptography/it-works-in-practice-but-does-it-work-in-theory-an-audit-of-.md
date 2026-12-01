---
title: "It Works in Practice, But Does It Work in Theory? An Audit of Lattice-Based Signatures"
date: "2026-11-29"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3113"
summary: "ML-DSA and FALCON (FN-DSA), the two lattice signature schemes selected for NIST standardization, are proven secure assuming an exact signer, i.e., one whose signatures follow exactly the distribution "
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

ML-DSA and FALCON (FN-DSA), the two lattice signature schemes selected for NIST standardization, are proven secure assuming an exact signer, i.e., one whose signatures follow exactly the distribution the proof analyzes. FALCON is not exact, nor are the ML-DSA variants that use a hyperball or a discrete Gaussian nonce, and the gap is not finite precision alone: the algorithm the FALCON specification prescribes already approximates the one the proof analyzes, even under exact arithmetic. No prior analysis composes approximation at every stage into the security argument. We compose every approximation in a signer into a single Renyi divergence claim, and to this end propose Renyi analysis tools and a one-dimensional Gaussian oracle that are of independent interest. For FALCON-512 at Q_s = 2^{64} signing queries, mathsf{ffSampling} needs 93 fractional bits on the stored twiddle factors to hold the approximation loss under one bit, and 4.19 bits of total security loss; at 53 fractional bits the worst-case center error is 2^{-4.9}, against the 2^{-42.5} the analysis requires. We further show that FALCON's specified one-dimensional Gaussian uses an acceptance bit that admits no relative error bound, and propose a fix. We also use the same composition framework and tools to obtain parameters for the hybrid sampler and for Dilithium-G, each at less than one bit of approximation loss.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3113) | 2026-11-29
