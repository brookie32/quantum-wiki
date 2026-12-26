---
title: "Fully Homomorphic Encryption without Rings: Plain LWE with a Practical Error Refresh"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3618"
summary: "Practical bootstrapping for fully homomorphic encryption relies on ring or module LWE. Plain LWE, the assumption of FrodoKEM, is the natural fallback should that structure ever be exploited, but it ha"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Practical bootstrapping for fully homomorphic encryption relies on ring or module LWE. Plain LWE, the assumption of FrodoKEM, is the natural fallback should that structure ever be exploited, but it has no practical bootstrapping, and the price of this fallback is unknown. We carry to plain LWE the error refresh recently proposed for FHEW/TFHE: after a modulus switch, the rounded error of a ciphertext is the only unknown, and we recover it modulo a small prime by rotating a packed table, at the cost of one external product per key bit. The same rotation multiplies two ciphertexts without error growth, computes the sign and evaluates arbitrary functions. The packing rests on a new circular assumption, specific to the cross terms of the packed keys, distinct from the usual affine assumptions on key-dependent messages and not reduced to LWE. At an estimated 128-bit security for the underlying LWE instances, conditional on the two circular assumptions stated in Appendix~A, and under the error model of Section~6, with a failure probability of 2^{-128} averaged over the key generation, a refresh takes 7.2~ms for 2-bit messages and 14~ms for 8-bit messages on an Nvidia H200. Against TFHE-rs on the same GPU, evaluating a function of a 2- to 6-bit message costs 4.0 to 5.7 times its programmable bootstrapping, and our throughput in batches, which we have not optimized, is 57 times lower; at 6 bits, our refresh alone is 1.6 times faster than that bootstrapping. Our keys take 1 to 7~GB.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3618) | 2026-12-24
