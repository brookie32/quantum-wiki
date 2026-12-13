---
title: "Efficient Publicly Verifiable Multi-Exponentiation for Outsourcing Cryptographic Computation to Untrusted Helpers"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3311"
summary: "Multi-exponentiation over finite cyclic group elements is a fundamental operation in many cryptographic systems based on the discrete logarithm setting. It underpins a wide range of applications, incl"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Multi-exponentiation over finite cyclic group elements is a fundamental operation in many cryptographic systems based on the discrete logarithm setting. It underpins a wide range of applications, including commitments (e.g., Pedersen commitments), digital signatures (e.g., BBS signatures), zero-knowledge proofs (e.g., Bulletproofs), and anonymous credential systems. However, computing multi-exponentiation is computationally intensive. Enhancing its efficiency will substantially improve the performance of a wide range of cryptographic systems. This paper presents an efficient protocol for outsourcing multi-exponentiation to an untrusted third-party helper, with public verifiability on the correctness of outsourced computations. Our protocol enables efficient public verification of multi-exponentiation using only a logarithmic number of group operations, which, to the best of our knowledge, is the fastest verification method in the discrete logarithm setting. We demonstrate several applications of our protocol, including verifiable proof computation outsourcing for Bulletproofs, multi-message BBS signatures and efficient public proof aggregation. We additionally extend our protocol to enable publicly verifiable computation of pairing-based inner product, for which no known algorithm currently achieves a computationally efficient speedup. As a consequence, we devise an efficient batch verification method for BLS signatures. We also provide open-source implementation of our protocols for performance evaluation.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3311) | 2026-12-11
