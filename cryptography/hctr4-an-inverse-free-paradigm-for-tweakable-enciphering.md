---
title: "HCTR4: An Inverse-Free Paradigm for Tweakable Enciphering"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3529"
summary: "Decrypting a sector with HCTR2 requires one inverse block-cipher call. We introduce HCTR4, an inverse-free tweakable enciphering scheme that uses only forward block-cipher calls for both encryption an"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Decrypting a sector with HCTR2 requires one inverse block-cipher call. We introduce HCTR4, an inverse-free tweakable enciphering scheme that uses only forward block-cipher calls for both encryption and decryption. We prove security against adaptive encryption and decryption queries under the pseudorandom permutation assumption on the block cipher and the AXU_3 assumption on the hash family. We further show how to construct an AXU_3 hash family from an almost-XOR-universal (AXU) hash family. Our single-key AES–POLYVAL instance derives the hash key from AES and supports messages of at least 32 bytes. A separate security proof for this instance yields a bound quadratic in the total number of message and tweak blocks. Under the same precomputation assumptions, our instance matches HCTR2 in both the number of AES calls and the number of finite-field multiplications.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3529) | 2026-12-22
