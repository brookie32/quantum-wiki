---
title: "HASE: Adaptive Erasure Decoding for HARE"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3501"
summary: "HARE reduces the public-key and ciphertext sizes of HQC through unbalanced weights, distance-informed erasure decoding, and covering-code compression. The distance-informed erasure decoding method use"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

HARE reduces the public-key and ciphertext sizes of HQC through unbalanced weights, distance-informed erasure decoding, and covering-code compression. The distance-informed erasure decoding method uses the gap between the two smallest Hamming distances from each received block to the inner Reed--Muller codewords to identify unreliable blocks and treats them as erasures for the outer Reed--Solomon decoder. We present HASE (Hamming Adaptive Single-Trial Erasures), which replaces the fixed-threshold distance-informed erasure decoding method in HARE with an adaptive algorithm that uses each block's full distance spectrum to select erasures jointly across all received blocks. Our adaptive rule is strictly less likely than the fixed-threshold rule to exceed the outer code's correction budget for any given transmitted codeword over a binary symmetric channel. We derive a computable upper bound on the decryption failure rate under a hypergeometric noise model and show that it meets the target for each parameter set. HASE reduces the combined size of the public key and ciphertext by 24.59%, 23.15%, and 19.99% at NIST security categories 1, 3, and 5, respectively, compared with HQC.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3501) | 2026-12-21
