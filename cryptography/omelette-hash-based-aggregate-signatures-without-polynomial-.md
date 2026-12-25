---
title: "Omelette: Hash-Based Aggregate Signatures without Polynomial Commitments"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3581"
summary: "Hash-based signatures rely only on the security of a hash function, which makes them a conservative choice for post-quantum security. They are also large, and they have no algebraic structure. Aggrega"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Hash-based signatures rely only on the security of a hash function, which makes them a conservative choice for post-quantum security. They are also large, and they have no algebraic structure. Aggregating them therefore means proving, with a succinct argument, that many hash checks pass. Existing aggregators do this with general-purpose proof systems built on polynomial commitments and low-degree tests. We present Omelette, an aggregate signature scheme for stateful hash-based signatures under independent keys that needs neither. Its core is a batch argument for relations whose witnesses are computationally unique, as openings of hash outputs are. After a single circuit check, the verifier folds a linear sketch of the witness table together with one scalar claim, and then checks a random sample of the original rows. In the classical random-oracle model, an expected polynomial-time extractor recovers a witness table that reproduces the submitted proof exactly, or else finds two distinct valid witnesses for one local input. This exactness gives a guarantee stronger than unforgeability, which we call history binding. Fix one honest signer and let all other keys be chosen adaptively. Under collision resistance, an accepted aggregate can be reproduced from the honest signer's exact signatures on the selected messages together with valid signatures at the other keys, except with negligible probability. We implement Omelette in C++20. For 32,768 distinct messages under eight-slot keys with a modified compression function, aggregation reduces the signature payload from 185.63 MB to 7.57 MB. On 16 cores, verifying the individual signatures takes 0.56 s and verifying the aggregate takes 4.15 s.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3581) | 2026-12-23
