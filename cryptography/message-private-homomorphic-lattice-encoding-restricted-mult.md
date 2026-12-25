---
title: "Message-Private Homomorphic Lattice Encoding: Restricted Multiplication and Beyond"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3578"
summary: "The BGGHNSVV homomorphic lattice encoding (EUROCRYPT 2014) allows one to derive a public key for a function before its input is chosen and to encode the input before the function is known. However, ev"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

The BGGHNSVV homomorphic lattice encoding (EUROCRYPT 2014) allows one to derive a public key for a function before its input is chosen and to encode the input before the function is known. However, evaluating BGGHNSVV labels generally requires access to the input in the clear. A standard approach is to encrypt the input using FHE and apply BGGHNSVV to the resulting ciphertext. This requires a BGGHNSVV label for every ciphertext bit and entails running the entire FHE evaluation circuit on these labels. The challenge is to achieve message privacy while preserving the flexibility and efficiency of BGGHNSVV. In this work, we study message-private homomorphic lattice encodings. Given a function F, an input public key, and a label for x, one can derive a label for F(x) without learning x. Crucially, the corresponding output public key can be derived from F and the input public key alone. Under the LWE assumption, we construct an efficiently evaluable encoding for restricted multiplication straight-line programs, in which each multiplication involves an original input bit. Under an additional circular security assumption, we extend the construction to all polynomial-size Boolean circuits. The per-input-bit overhead relative to BGGHNSVV is one bit in the label and one additional matrix of the same dimensions in the public key.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3578) | 2026-12-23
