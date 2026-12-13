---
title: "Flipping CRYSTALS: Generic Key Recovery via Rowhammer in Kyber and Dilithium"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3328"
summary: "The CRYSTALS suite, standardized by NIST as FIPS 203 and FIPS 204, comprises the Kyber key encapsulation mechanism and the Dilithium digital signature algorithm. Both schemes share closely related pol"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

The CRYSTALS suite, standardized by NIST as FIPS 203 and FIPS 204, comprises the Kyber key encapsulation mechanism and the Dilithium digital signature algorithm. Both schemes share closely related polynomial sampling procedures. In this paper, we present the first unified Rowhammer fault injection attack targeting this shared sampling logic in standard implementations. We demonstrate that a single-bit flip enables full secret key recovery for both schemes, revealing a previously unexplored vulnerability in this fundamental building block. Specifically, for Kyber, a single fault injected during key generation reduces key extraction to a system of linear equations that can be solved in seconds. For Dilithium, we uncover two distinct fault attack vectors against the signing phase. We validate the practical feasibility of our unified attack via end-to-end Rowhammer experiments on reference implementations, successfully extracting the complete secret keys. Finally, we propose targeted mitigations and discuss implementation requirements for fault-resistant post-quantum cryptography.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3328) | 2026-12-12
