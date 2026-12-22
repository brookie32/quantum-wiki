---
title: "Solving Concealed ILWE by Graduated Non-Convexity"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3504"
summary: "In nearly all signature schemes, security relies heavily on the quality of the randomness used. ML-DSA (the new standard algorithm for post-quantum signatures) is no exception to this rule and even a "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

In nearly all signature schemes, security relies heavily on the quality of the randomness used. ML-DSA (the new standard algorithm for post-quantum signatures) is no exception to this rule and even a tiny leakage about the nonce allows to recover the secret key. In ML-DSA, the signature contains (extbf{z} = extbf{y} + c,extbf{s}_1,c), where extbf{s}_1 is part of the secret key and extbf{y} is the nonce. Imperfect side-channel leakage on extbf{y} therefore yields noisy linear equations on extbf{s}_1 = c^{-1}(extbf{z} - extbf{y}). Recovering extbf{s}_1 from a set of noisy equations was studied by Damm et. al. (Asiacrypt 2025). In particular, they demonstrated that the generic least-squares method was not the most suitable (due to rejection sampling), they formally defined a tailored problem called Concealed ILWE, and proposed new methods for solving it. In this work, we introduce a new family of solvers for Concealed ILWE based on Graduated Non-Convexity, we give theoretical intuition on the convergence of the solver and study its trimmed hard-threshold limit. Through numerous benchmarks, we demonstrate that our solver outperforms state-of-the-art solvers, thereby reducing the number of noisy equations required to recover the key in ML-DSA implementations.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3504) | 2026-12-21
