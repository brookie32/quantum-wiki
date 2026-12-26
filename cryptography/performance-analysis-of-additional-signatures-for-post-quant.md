---
title: "Performance Analysis of Additional Signatures for Post-Quantum Cryptography"
date: "2026-12-23"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3596"
summary: "The diversification of post-quantum digital signatures makes implementation-level performance evidence important for cryptographic migration. This paper analyses a benchmark of liboqs 0.18.0-dev condu"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

The diversification of post-quantum digital signatures makes implementation-level performance evidence important for cryptographic migration. This paper analyses a benchmark of liboqs 0.18.0-dev conducted on an Amazon Web Services (AWS) EC2 exttt{t3.medium} instance running 64-bit Windows. The benchmark covers 293 complete parameter-set and interface configurations across 12 signature families. These encompass ML-DSA, Falcon, SLH-DSA, CROSS and eight of the nine additional signature candidates that advanced to round three of the NIST process in May 2026. Detailed case studies cover all 109 measured configurations of the eight remaining Round 3 candidates, including 12 SDitH3 variants. ML-DSA-44 achieves the lowest reported mean key-generation latency (172.386~mus); ML-DSA-44-extmu has the lowest signing mean (465.777~mus), while Falcon-512 achieves the lowest mean verification latency (90.906~mus). Among the eight additional candidates, MAYO-2 has the lowest observed signing and verification means (0.770 and 0.105~ms). AES variants of QR-UOV and SNOVA show consistent verification advantages over their matched alternatives, whereas UOV public-key compression increases mean verification latency. Matched SDitH3 short/fast variants have median signing and verification latency ratios of 2.86 and 2.63, respectively. The fast SLH-DSA variants reduce signing latency at the expense of slower verification. A three-operation, latency-only Pareto analysis identifies four non-dominated configurations. An additive workload model illustrates how key reuse and verification demand affect the relative computational costs of ML-DSA and Falcon. The benchmark contains 169 configurations with fewer than ten iterations in at least one operation and 220 verification measurements whose reported population standard deviation exceeds the mean. These limitations, the unknown implementation paths and the absence of independent repeated runs restrict the conclusions to descriptive observations of the supplied build, rather than establishing security rankings or architecture-independent performance comparisons.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3596) | 2026-12-23
