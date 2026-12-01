---
title: "Low-Data-Complexity Linked Fault Analysis of BAKSHEESH with RARS-Based RISC-V Instruction-Set Validation"
date: "2026-11-28"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3102"
summary: "BAKSHEESH is a 2024 lightweight block cipher that replaces GIFT-128's degree-3 S-box with a degree-2, 3-AND-gate S-box comprising a non-trivial linear structure, cutting the cost of side-channel maski"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

BAKSHEESH is a 2024 lightweight block cipher that replaces GIFT-128's degree-3 S-box with a degree-2, 3-AND-gate S-box comprising a non-trivial linear structure, cutting the cost of side-channel masking by approximately 2.43imes. However, it makes no claim of resilience against Differential Fault Analysis (DFA). In this work, we consider Linked Fault Analysis (LFA) comprising an instruction-skip fault model in which a faulty intermediate value is linked to a second, fault-free intermediate value rather than to its own correct counterpart. Specifically, we mount Linked Differential Fault Analysis (LDFA) and Linked Ineffective Fault Analysis (LIFA) against the final round of BAKSHEESH. We show that BAKSHEESH's linear, bit-permutation-based diffusion layer and its full-round key XOR equally enable a clean equivalent-subkey peeling argument with 31 single-fault ciphertexts, which reduces the key search space to 2^4 candidates with 100% success over 25 independent random-key trials in simulation. Moreover, the ineffective-fault variant achieves the same collapse in the experimental results, at an empirical mean cost of 508.9 plaintext queries against a theoretical prediction of 496 (31 imes 16). We further show that BAKSHEESH's 1-bit-rotation key schedule is a double-edged design choice: unlike half-round key injection scheme of GIFT-128 that requires key recovery across two rounds, BAKSHEESH permits full-round key recovery in a single round. Thus, it recovers a single round's equivalent subkey resulting in recovery of the entire master key, requiring no further key-schedule inversion. In addition, we quantify a case of unknown fault location in a pair of nibbles, which the base LFA methodology leaves unaddressed. We validate the analysis by implementing BAKSHEESH's round function in RV32I instruction set and executed the instruction skip threat model on the RARS simulator. Finally, we design and evaluate four lightweight countermeasures (register zeroing, loop shuffling, and infective diffusion) that reduce attacker success from 100% to 0.0% with <1.2% cycle overhead.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3102) | 2026-11-28
