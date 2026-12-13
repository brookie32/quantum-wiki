---
title: "DOOM: Removing Affine-Cube Structure from a Mixed-Moduli OPRF"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3339"
summary: "A public binary output mixer can obstruct single-coordinate differential attacks while leaving the higher-order additive geometry required for chosen-input key recovery completely intact. We prove thi"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

A public binary output mixer can obstruct single-coordinate differential attacks while leaving the higher-order additive geometry required for chosen-input key recovery completely intact. We prove this directly for an encoded-input Crypto Dark Matter weak pseudorandom function: summing four chosen evaluations over any binary affine square annihilates every varying linear coordinate after reduction modulo 3, an algebraic cancellation invariant under every invertible binary mixer Psi in GL_{256}(F_2). Families of parallel squares collapse the output into a low-dimensional F_3 subspace, exposing the exact active coordinate set and yielding a rank-255 linear system for the 256-bit secret key. Across 200 of 200 independent trials against the shipped OpenMPCC matrices, our solver recovers every bit of the secret key in a median of 1,201 queries (25.37 to 25.40 ms on Linux x86-64 and 45.60 to 47.24 ms on Apple Silicon). We then construct DOOM (Dual-daBit Output-Mixed OPRF via Mobius). DOOM maps each 128-bit input onto the norm-one torus T_1 setminus {1} subset F_{2^{256}}^{imes} through the Mobius bijection E_{Mob}(x) = (x + gamma) / (x + gamma^q), enforcing an exact Sidon invariant: no four distinct encoded inputs ever XOR to zero, eliminating every binary affine cube of dimension at least two unconditionally. We prove simultaneous torus rank-separation bounds exceeding 209 bits at rank floor 212 and Artin-Schreier character-sum bounds (2sqrt{q} + 1 and 4sqrt{q}), then authenticate the torus relation in private evaluation using one degree-2 QuickSilver check with zero field inversion in-circuit and locally rotated daBit masks. Across two independent hosts, DOOM cuts encoding VOLEs by 96.2% (3,328 to 128), lowers input-check wire cost by 25.0% (512 to 384 bits), reduces online communication to 192.9 bytes/query at batch 1,024, and cuts batch-1,024 online latency by 45.2% on Apple Silicon (298.5 us) and 34.5% on Linux x86-64 (158.8 us).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3339) | 2026-12-12
