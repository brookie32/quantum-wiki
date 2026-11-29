---
title: "Triptych: Scalable Threshold ML-DSA with Low Online Communication"
date: "2026-11-27"
updated: "2026-11-29"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3084"
summary: "ML-DSA is a NIST-standardized post-quantum digital signature scheme from lattice assumptions. A threshold protocol for ML-DSA allows a set of parties, holding secret shares of the signing key, to join"
last_verified: "2026-11-29"
review_by: "2027-02-27"
stale: false
---

ML-DSA is a NIST-standardized post-quantum digital signature scheme from lattice assumptions. A threshold protocol for ML-DSA allows a set of parties, holding secret shares of the signing key, to jointly produce a signature without revealing the key. Prior works on threshold ML-DSA either cannot scale to a large number of parties, or suffer greatly from high rounds and communication overhead, even when only counting the online phase. In this paper, we propose a scalable threshold ML-DSA protocol (called Triptych) with low online communication, which is UC-secure against all-but-one malicious corruptions and compatible with the FIPS 204 standard. At the center of our protocol is a three-phase design: (1) inexpensive offline Boolean computation prepares secret state, (2) leaving only a small residual circuit for offline authenticated garbling, and (3) online evaluation. By a combination of protocol-level and circuit-level optimizations, including an online-offline comparator that shortens the norm checks of ML-DSA-44 from 18-bit to 8-bit comparisons, our protocol, Triptych, only takes 0.49 MB of communication per party and four rounds in the online phase for one ML-DSA-44 signing attempt with 64 parties, which is about 10× and 21× less communication than round-optimized Quorus (USENIX Security 2026) and SHIELD (IEEE S&P 2026), respectively. This is achieved while the offline circuit cost is also significantly reduced.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3084) | 2026-11-27
