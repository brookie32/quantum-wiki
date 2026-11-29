---
title: "Falcon’s Efficient Cousin: Optimal Trapdoor Quality with Linear Signing Memory"
date: "2026-11-27"
updated: "2026-11-29"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3088"
summary: "Falcon, standardized by NIST as FN-DSA, produces the smallest signatures of any standardized post-quantum scheme, but its signing procedure needs a precomputed tree of Theta(nlog n) real numbers, wher"
last_verified: "2026-11-29"
review_by: "2027-02-27"
stale: false
---

Falcon, standardized by NIST as FN-DSA, produces the smallest signatures of any standardized post-quantum scheme, but its signing procedure needs a precomputed tree of Theta(nlog n) real numbers, where n is the ring degree, and draws each of its 2n integer samples with a different secret dependent standard deviation. Both properties make it expensive on constrained devices and hard to protect against side channels, which is why the simpler ring level sampler of Ducas and Prest was adopted in Mitaka and Antrag. That sampler pays for its simplicity with the trapdoor quality alpha, the factor by which the width of the signature distribution exceeds the normalized volume sqrt q of the lattice for a modulus q; the loss was flagged as an open problem by the Mitaka and only partly closed by Antrag, and Falcon-512 was recently shown to barely meet its claimed security target. In this work, we describe the family of samplers obtained by unrolling the ring tower to an adjustable depth ell, and we prove that the resulting quality alpha_{ell} is the largest arithmetic mean of the values Sigma(zeta)/q over dyadic blocks of 2^{ell} embeddings zeta, where Sigma=f{f^{*}}+g{g^{*}} is attached to the secret pair (f,g). The two endpoints of the family are the ring level sampler and Klein--GPV, so the gap between them is quantified precisely. We prove the matching lower bound alphage|(f,g)|/sqrt qge1, give a trapdoor generation that attains it, and obtain a sampler of near optimal quality with Theta(n) memory, a single fixed sampling width and 2^{ell+1} sequential stages instead of 2n. Our scheme gains 6 bits of security and 29 bytes over Falcon-512 at equal ring degree and modulus.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3088) | 2026-11-27
