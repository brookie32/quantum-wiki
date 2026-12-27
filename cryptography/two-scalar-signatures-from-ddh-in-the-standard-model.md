---
title: "Two-Scalar Signatures from DDH in the Standard Model"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3636"
summary: "We construct a stateless signature scheme whose signatures consist of only two scalars, based on the Decisional Diffie--Hellman (DDH) assumption and without bilinear pairings or random oracles. For ev"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

We construct a stateless signature scheme whose signatures consist of only two scalars, based on the Decisional Diffie--Hellman (DDH) assumption and without bilinear pairings or random oracles. For every polynomial bound Q on the number of signing queries, the scheme is existentially unforgeable under adaptive chosen-message attacks, and for suitable parameters, the loss in DDH advantage is roughly linear in Q. Our construction relies on two new primitives that may be of independent interest, namely public marker functions and chameleon programmable hash functions. Compared to previous constructions, our scheme substantially reduces the signature and verification key sizes and improves the efficiency of signing and verification. Moreover, all group operations in signing are independent of the message and can be performed offline. We implement our scheme over NIST P-256, which yields 64-byte signatures. For Q=2^{64}, the verification key has a size of 1.93 MB, and on an Apple M1 processor, the offline and online phases of signing take 232 ms and 18.5 mus, respectively, while verification takes 166 ms.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3636) | 2026-12-25
