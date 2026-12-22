---
title: "A Geometric Approach to Provable Security in Symmetric Primitives"
date: "2026-12-20"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3489"
summary: "A classical proof of block cipher security can follow the transcript of an adversary's queries and the cipher oracle's replies. When queries are made in superposition, measuring the replies to obtain "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

A classical proof of block cipher security can follow the transcript of an adversary's queries and the cipher oracle's replies. When queries are made in superposition, measuring the replies to obtain such a transcript can destroy interference. Inspired by Tim Beyne's geometric approach to symmetric-key cryptanalysis, we separate the structure of the cipher from the adversary's adaptive choices. We represent each unordered set of input–output pairs by a vector. Its squared length gives the probability that the cipher agrees with the pairs, while inner products account for interference between possible replies. This yields a linear program for optimal classical distinguishing and a semidefinite program for its quantum counterpart. The dual programs explain how classical transcript bounds and quantum query recording both yield security proofs by controlling the effect of one query at a time. We apply the quantum dual to balanced Feistel networks with independent uniform round functions. For polynomially many adaptive quantum queries, we prove that four rounds suffice for security under chosen-plaintext attacks and five under chosen-ciphertext attacks. Together with known quantum distinguishers, these bounds establish the minimum number of rounds for balanced Feistel in each model.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3489) | 2026-12-20
