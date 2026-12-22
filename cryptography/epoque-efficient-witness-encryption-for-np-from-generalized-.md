---
title: "EPOQUE: Efficient Witness Encryption for NP from Generalized Affine Determinant Programs Towards a Post-Quantum Era"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3547"
summary: "Witness encryption enables encryption of a message with respect to an NP statement, such that decryption is possible given a valid witness for that statement. In this work, we revisit witness encrypti"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Witness encryption enables encryption of a message with respect to an NP statement, such that decryption is possible given a valid witness for that statement. In this work, we revisit witness encryption based on affine determinant programs (ADPs) following recent attacks against the original ADP and arithmetic ADP (AADP) constructions. These attacks exploit tensor flattenings, which transform tensors into matrices whose ranks may reveal structural properties of the underlying ciphertext. To address these attacks, we introduce a generalized ADP framework and propose three complementary countermeasures, namely a Koszul component that increases the rank of such flattenings, a homogeneous quadratic arithmetic program (HQAP) transform that eliminates circuit sparsity and reduces ciphertext size, and a compression space component that hides exploitable algebraic structures. We then combine these components into a new witness encryption candidate and analyze its security against a broad range of attacks, including tensor flattening and MinRank-based attacks. To isolate the effect of the new ADP construction, we use the BN254-based SNARK verifier from the original AADP paper as a common benchmark. For this verifier, the estimated ciphertext size decreases from several hundred terabytes to approximately 0.80 TB. We also include an estimate for BLS12-381, showing that it yields comparable ciphertext numbers. Moreover, in contrast to approaches based on discrete logarithms, ADPs are plausibly post-quantum secure. We therefore outline a post-quantum instantiation with a hash-based SNARK, whose proofs can be kept small since in our setting a decryptor can afford a long proving time.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3547) | 2026-12-22
