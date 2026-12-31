---
title: "SoK: Post-Quantum Electronic Voting"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3709"
summary: "Ballots published today may be decrypted by a quantum computer in the future, so electronic voting needs post-quantum privacy long before such a computer exists. While post-quantum cryptography is now"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Ballots published today may be decrypted by a quantum computer in the future, so electronic voting needs post-quantum privacy long before such a computer exists. While post-quantum cryptography is now being standardized and deployed, post-quantum electronic voting remains a research topic, but it has lately moved from isolated building blocks to complete protocols with prototype implementations. However, the schemes differ in tally method and trust model, report their costs under conditions that cannot be compared, and several have turned out to be flawed. In this work, we systematize post-quantum electronic voting. A systematic literature search yields 55 works, which we classify by hardness assumption, tally method, trust model, and verifiability, and whose costs we compare. For the rest of the work, we focus on lattice-based schemes, which are the most developed: they account for almost all complete protocols and implementations. We take the public code of six representative schemes, covering mix-nets, homomorphic tallying, and homomorphic secret sharing, and make each run a complete election in which every proof is implemented and verified. As is natural for research prototypes, every codebase needed fixes that affect security, and in five of the six a cheating prover could pass verification; we fix these issues and benchmark all six schemes under common conditions. Finally, we update the most promising schemes, namely the re-encryption mix-net of Aranha~et~al. (ACM CCS 2023), the decryption mix-net of Bootle~et~al. (PKC 2025), and the homomorphic tallying scheme of Farzaliyev~et~al. (Journal of Cryptology 2025), with techniques that appeared after their publication: improved lattice-based zero-knowledge proofs, module lattice techniques, and, for the re-encryption mix-net, threshold decryption with adaptive hints. For the re-encryption mix-net of Aranha~et~al., this reduces the cost per ballot by more than an order of magnitude, which makes it cheaper than the decryption mix-net of Bootle~et~al., the most efficient published design. We conclude with open problems in both cryptographic building blocks and engineering practice.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3709) | 2026-12-30
