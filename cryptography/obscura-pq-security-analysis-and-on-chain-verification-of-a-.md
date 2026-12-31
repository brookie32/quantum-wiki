---
title: "Obscura-PQ: Security Analysis and On-Chain Verification of a Lattice-Based Linkable Ring Signature on the Algorand Blockchain"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3669"
summary: "Privacy-preserving protocols on public blockchains leave permanent cryptographic records. When these rest on discrete-logarithm assumptions, a future quantum adversary could analyze them retroactively"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Privacy-preserving protocols on public blockchains leave permanent cryptographic records. When these rest on discrete-logarithm assumptions, a future quantum adversary could analyze them retroactively and trace transactions to their origins. We investigate whether a lattice-based linkable ring signature can be verified natively by a smart contract within the computational constraints of a production virtual machine on the Algorand blockchain, and characterize the security guarantees that can be established under these constraints. We specify Obscura-PQ, a linkable ring signature over ℤ_q[X]/(X^n+1) that combines a Module-SIS coin commitment, a Ring-LWE serial number, and an AOS-style challenge chain over two response-sharing relations with rejection-sampled responses. In the classical random-oracle model we prove serial-number soundness, unforgeability under adaptive signing queries, two-signature anonymity, and balance against adversarially formed deposits, each with an explicit parametric bound. Mapping the parameter space reveals a tension between the 64-bit word size, which caps the modulus, and the Gaussian masking width, which inflates the bound behind balance; under a core-SVP model, every assumption first reaches 2¹²⁸ in the standard regime at dimension 2048. Verification fits the Algorand Virtual Machine through incomplete-NTT evaluation, box storage, and a resumable phase machine that refines the monolithic verifier. A testnet instance at n = 512, whose parameters are not post-quantum secure (approximately 2⁵² core-SVP for soundness), demonstrates feasibility: measured withdrawals take 3.6 to 34.2 minutes (median) and 7.36 to 74.26 ALGO for ring sizes 1 to 10, dominated by 37 sequentially confirmed verification phases per member.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3669) | 2026-12-30
