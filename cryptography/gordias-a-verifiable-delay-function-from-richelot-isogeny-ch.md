---
title: "Gordias: A Verifiable Delay Function from Richelot Isogeny Chains"
date: "2026-12-13"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3346"
summary: "A verifiable delay function (VDF) [Boneh et al., CRYPTO 2018] takes a given number of sequential steps to evaluate, and the outcome can be efficiently verified without any secret information. A natura"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

A verifiable delay function (VDF) [Boneh et al., CRYPTO 2018] takes a given number of sequential steps to evaluate, and the outcome can be efficiently verified without any secret information. A natural way to achieve this is via some succinct proof of the evaluation. [De Feo et al., ASIACRYPT 2019] remove the proof by choosing a function whose correctness is an algebraic identity on elliptic curves, and the verifier then simply recomputes the same. Since elliptic curves can be seen as abelian varieties in one dimension, considering higher genus curves is a natural exploratory step, reducing the parameter size required to reach the same security level; isogenies between Jacobians of hyperelliptic curves go even farther in this regard. We construct, study, implement, and evaluate Gordias, a VDF based on chains of Richelot (2,2)-isogenies between genus-two Jacobians of abelian varieties. Our construction achieves correctness and is perfectly sound. We analyze known isogeny-based attacks that could break sequentiality; specifically, a genus-two shortcut attack from KLPT^2 [Castryck et al., CRYPTO 2025] and the Ibukiyama-Katsura-Oort (IKO) [Ibukiyama et al., Compositio Mathematica (Volume 57) 1986] and show two methods to prevent the same. Given a security parameter lambda, our verification is lambda^3, outperforming all current constructions. Our evaluations show that our verifier, after precomputation, is about 2imes faster than De Feo et al.'s F_{p^2} version, while their prime-field F_p version remains faster.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3346) | 2026-12-13
