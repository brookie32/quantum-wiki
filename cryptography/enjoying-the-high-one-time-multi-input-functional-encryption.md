---
title: "Enjoying the High: One-Time Multi-Input Functional Encryption for Polynomials"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3313"
summary: "Multi-input functional encryption (MIFE) enables fine-grained computation over data encrypted by multiple clients by issuing function-specific decryption keys. Since full-fledged MIFE requires impract"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Multi-input functional encryption (MIFE) enables fine-grained computation over data encrypted by multiple clients by issuing function-specific decryption keys. Since full-fledged MIFE requires impractical tools, even in the presence of just one client, efficient constructions from standard assumptions are known only for restricted function classes such as affine or quadratic functions. In this work, we present a compact MIFE scheme for polynomials of arbitrary degree by focusing on schemes restricted to one ciphertext per client, so-called one-time MIFE schemes. Our construction is recursive, using a one-time function-hiding MIFE scheme for degree D-1, in which the decryption key hides the function it encodes, to build a one-time MIFE scheme for degree D. This MIFE scheme for degree D can in turn be made function-hiding using a single-input function-hiding scheme for affine functions. Consequently, arbitrary degrees can be obtained by iterating this construction, starting from a linear base case. The security of our construction relies directly on the security of its underlying building blocks, without any additional hardness assumptions. We present our scheme as a partially function-hiding scheme that lets each decryption key designate which coefficients stay secret and which are public, improving efficiency for sparse polynomials without affecting the fully function-hiding and non-function-hiding variants.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3313) | 2026-12-11
