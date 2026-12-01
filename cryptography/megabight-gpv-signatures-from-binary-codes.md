---
title: "MegaBight: GPV Signatures from Binary Codes"
date: "2026-11-28"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3101"
summary: "We present MegaBight, a new family of Full-Domain-Hash (FDH) signatures based on binary codes, following the framework of Gentry, Peikert and Vaikuntanathan (GPV). The first code-based FDH scheme foll"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

We present MegaBight, a new family of Full-Domain-Hash (FDH) signatures based on binary codes, following the framework of Gentry, Peikert and Vaikuntanathan (GPV). The first code-based FDH scheme following the GPV framework, SURF, relied on binary (U,U+V) codes. It was broken by a hull attack which crucially exploited the structure of the binary field. A repair was given by Wave which moved to the ternary field. Our idea for returning to binary codes while avoiding the hull attack is rather simple: instead of increasing the alphabet size from two to three, we increase the number of underlying codes from two to three. To this aim, we introduce generalized (U,U+V,U+V+W) codes built from three binary codes. We provide a decoding algorithm with an associated rejection sampling to prove the average preimage sampling property required by the GPV framework, i.e., signatures are independent of their underlying trapdoor. Security then relies on the hardness of decoding a random binary code in the multiple-target setting and the indistinguishability of public codes from random codes. We propose parameters targeting 128 bits of security, with signatures of about 676 bytes and for public keys of 7.35 megabytes. The scheme enjoys very fast verification.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3101) | 2026-11-28
