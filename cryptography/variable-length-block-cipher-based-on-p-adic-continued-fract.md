---
title: "Variable Length Block Cipher Based on p-adic Continued Fractions"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3526"
summary: "Symmetric block ciphers operate on predefined fixed-size blocks (e.g., 128 bits), limiting their flexibility in directly processing variable-length data. Consequently, longer messages must be segmente"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Symmetric block ciphers operate on predefined fixed-size blocks (e.g., 128 bits), limiting their flexibility in directly processing variable-length data. Consequently, longer messages must be segmented into multiple fixed-size blocks, requiring successive encryption and decryption operations and, in certain cases, additional padding to accommodate incomplete blocks. To address these limitations of block ciphers, we propose a Variable Length Block Cipher Based on p-adic Continued Fraction (CF-VBC), a randomized symmetric encryption scheme that encrypts words of varying lengths (up to a predefined maximum characters), as single units without dividing them into fixed-size blocks. We use Browkin I p-adic continued fractions to represent an encoded plaintext through sequences of partial quotients, enabling variable-length encryption and decryption. To the best of our knowledge, this is the first application of p-adic continued fractions for both encryption and decryption, rather than their (real continued fraction) established use in cryptanalysis. We establish the security of the proposed scheme in the IND-CPA framework under the Structured Decisional Approximated Greatest Common Divisor (SDGCD) assumption.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3526) | 2026-12-22
