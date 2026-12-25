---
title: "Birds of a Feather Fold Together"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3585"
summary: "Post-quantum polynomial commitments currently trade gigabytes of Reed-Solomon codeword memory in hash-based schemes against slow recursive verification, structured non-standard assumptions, offline fo"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Post-quantum polynomial commitments currently trade gigabytes of Reed-Solomon codeword memory in hash-based schemes against slow recursive verification, structured non-standard assumptions, offline folding schedules, or heuristic norm checks in lattice-based schemes. We introduce Kestrel, a transparent multilinear polynomial commitment scheme from standard unstructured Module-SIS with linear-time proving, no global NTTs, O(1)-memory committing, and millisecond verification. At its core lies an exact, central-limit-free modular soundness theorem for dense and block-sparse random projections—mechanized in Lean 4—paired with a modular denominator reset that keeps extracted witness norms flat across folding layers. Because the commitment encodes no opening schedule, the same 3–5 KiB commitment opens at proof time either for speed or for 58–65 KiB proofs near the linear-MSIS floor, while serving prime-field polynomials, RISC-V zkVM traces (Jolt), Falcon-512 aggregation (Peregrine), and binary fields (Kestrel_{F_2}). We implement Kestrel and its applications in pure Rust (Talon) and evaluate them on a 16-core CPU at 128-bit post-quantum MSIS security. On 2^{28}-coefficient 32-bit polynomials, Kestrel commits and opens in 0.40 s within 1.3 GiB of RAM, with sub-0.1 ms setup and 5.9 ms verification in fast mode or 59.1 KiB proofs in compact mode against the same commitment. Across 14 RISC-V workloads in Lattice Jolt, it runs with 0.2 ms fast-mode setup, proves up to 2.65 MHz within 0.87 GiB of RAM, and produces 78–90 KB compact proofs or 4.5–7.5 ms fast verification. Peregrine aggregates 32,768 Falcon-512 signatures in 0.98 GiB of RAM at 68–73K sig/s, with 61 KiB compact proofs or 5.9 ms epoch-registry verification. Over binary fields, Kestrel_{F_2} commits 2.72 billion bits in 0.66 GiB of RAM at 4.13 GB/s under universal extraction (5.61 GB/s on random witnesses), with 59–60 KiB proofs and 6.7–7.5 ms verification.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3585) | 2026-12-23
