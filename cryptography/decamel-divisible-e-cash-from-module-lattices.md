---
title: "DECaMeL: Divisible E-Cash from Module Lattices"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3329"
summary: "E-cash reproduces physical cash in the digital world, allowing users to withdraw digital money and pay with it anonymously. Practical e-cash schemes extend it with offline merchant support, divisible "
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

E-cash reproduces physical cash in the digital world, allowing users to withdraw digital money and pay with it anonymously. Practical e-cash schemes extend it with offline merchant support, divisible wallets from which one payment spends several units, and compact wallet representations. We present DECaMeL (Divisible E-Cash from Module Lattices), the first post-quantum divisible e-cash scheme. At its core is a new pseudorandom function, the CRoCoDiLe PRF. To our knowledge, CRoCoDiLe is the first lattice-based delegatable constrained PRF to achieve both collision resistance and strong key pseudorandomness. It is also suitable for efficient proofs in zero knowledge. We thus believe it to be of independent cryptographic interest. We provide a parameter set and an open-source implementation of DECaMeL targeting 128 bits of classical security over a bank key pair's lifetime. On a single core, the zero-knowledge arguments, which dominate the cost of withdrawing and paying, are each generated and verified in a median time of at most one second, and coins are of practical size.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3329) | 2026-12-12
