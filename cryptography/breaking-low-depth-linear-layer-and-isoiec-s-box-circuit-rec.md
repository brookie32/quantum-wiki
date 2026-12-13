---
title: "Breaking Low-Depth Linear Layer and ISO/IEC S-Box Circuit Records via Layer-Wise Shared-Pair Trees, DAG-Adjacent Value-Set Search, and 2,040-Automorphism Tower-Field Transfer"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3315"
summary: "We present two algorithmic advances for combinational Boolean and XOR circuit synthesis and apply them across the official NIST Circuit Complexity linear benchmark suite and five internationally stand"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

We present two algorithmic advances for combinational Boolean and XOR circuit synthesis and apply them across the official NIST Circuit Complexity linear benchmark suite and five internationally standardized ISO/IEC 18033-3 and ISO/IEC 29192-2 block-cipher S-boxes. First, for low-depth 2-input d-XOR linear layers over F_2^n, we introduce a Layer-by-Layer Shared-Pair Balanced-Tree Constructor coupled with 24-thread Rust Surgical Pincer (MFFC + shared-hub cone excision) and DAG-Adjacent Value-Set Optimization (2->1 and 3->2 helper collapses in primal and dual M^T spaces). Head-to-head against live December 11, 2026 records in usnistgov/Circuits and Joe-b-20/xor-circuit-research, our method achieves 14 direct low-depth world records saving a combined 3,328 XOR gates (up to -564 gates / -53.5% on Khazad at depth 5, -438 on FOX MU8, -427 on KLSW17-M inverse, -422 on JPST17 inverse, -321 on SKOP15 inverse, and -309 on Whirlpool), with three depth-5 circuits strictly dominating published depth-6 records at strictly smaller depth (5 < 6). We additionally establish 8 brand-new minimum-achievable-depth (D_min) realizations matching the exact information-theoretic bound ceil(log_2(max_i wt(M_i))) on official NIST 64x64 and 32x32 MDS matrices, plus a 196-XOR depth-7 (D_min) circuit for the GOST R 34.12-2015 Kuznyechik single-step l-function (-52.8% vs. direct evaluation). Second, we prove exact F_{2^8}-inversion affine equivalences for five internationally standardized S-boxes — CLEFIA S1, ARIA S2 (SB2), ARIA S2^-1 (SB4), SM4, and Camellia S1-S4 — and perform exhaustive 2,040-automorphism conjugation across 41 distinct compact tower-field cores followed by 256-bit SIMD polarity-aware zero-NOT {AND, XOR, XNOR} optimization. We establish 163 strictly non-dominated zero-NOT Pareto circuits across all five standards, reaching 105 total gates for CLEFIA S1 (A=32, AD=5, GD=24), 107 gates for ARIA S2^-1, 108 gates for ARIA S2 and SM4 (-7 gates vs. published 32-AND SM4), and 110 gates for Camellia S1-S4 (with 0-gate wire-rotation derivations for S2, S3, S4), together with the first-ever 28-AND (minimum multiplicative complexity, 128-134 gates) and first-ever AD=3 (minimum multiplicative depth, 140-143 gates) circuits for all five international standards. Combined with our 33 retained AES Inverse S-Box (zero-NOT), unified AES [MC; InvMC], and standardized d-XOR Pareto records, all 91 headline circuits pass zero-trust triple verification.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3315) | 2026-12-11
