---
title: "Two-Round Lattice-Based Threshold Signatures with Single-Column Dual Simulation"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3695"
summary: "Threshold signatures allow any t of n parties to jointly sign under a single verification key, and two-round lattice constructions minimize online latency for post-quantum deployment. For small commit"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Threshold signatures allow any t of n parties to jointly sign under a single verification key, and two-round lattice constructions minimize online latency for post-quantum deployment. For small committees, a central challenge is to keep both signatures and per-signer communication small while proving security under standard lattice assumptions. We present a compact two-round lattice-based threshold signature scheme for small committees based solely on standard Module-LWE and Module-SIS. Our main technical contribution is a single-column dual simulation technique tailored to replicated secret sharing. With up to t - 1 static corruptions, isolating the simulation to a single unknown elementary share lets one message-dependent commitment vector serve every active set, while removing the extra commitment matrix of prior dual-simulation schemes. Combined with modulus-switching compression, this yields smaller parameters and compact signatures. Assuming trusted key distribution, we prove unforgeability under static corruptions in the classical random-oracle model. For n = 4, 6, 8 at 128-bit classical security, fixed-length signatures measure 4418, 4820, and 5448 bytes with 8.64-10.91 kB of per-signer communication per attempt. In Go benchmarks including retries, signing takes 1.56-1.90 ms locally, and with two-candidate batching completes in 4.0-5.4 ms on a LAN and 445-565 ms on a trans-Pacific WAN.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3695) | 2026-12-30
