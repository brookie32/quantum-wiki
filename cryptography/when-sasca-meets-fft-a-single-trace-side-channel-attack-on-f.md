---
title: "When SASCA Meets FFT: A Single-Trace Side-Channel Attack on Fixed-Point Falcon FFT"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3703"
summary: "While single-trace Soft-Analytical Side-Channel Attacks (SASCA) on the Number Theoretic Transform (NTT) are well studied, Falcon has largely remained unexplored due to its floating-point Fast Fourier "
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

While single-trace Soft-Analytical Side-Channel Attacks (SASCA) on the Number Theoretic Transform (NTT) are well studied, Falcon has largely remained unexplored due to its floating-point Fast Fourier Transform (FFT). Recent embedded implementations of Falcon adopt constant-time 64- to 128-bit fixed-point arithmetic, whose single-trace security has not yet been evaluated. Extending SASCA to fixed-point FFTs faces two structural obstacles: non-modular carry propagation expands intermediate variable domains up to 2^128, and complex butterflies form over 3,000 cycles of length 4 that destabilize loopy Belief Propagation (BP). In this paper, we present the first single-trace SASCA against constant-time fixed-point Falcon FFT implementations. Exploiting the narrow integer support of secret coefficients, we combine Bayesian variable elimination, asymmetric clustering with cutset conditioning in Layers 1-2, and binary-tree clustering in Layers 3-8 to compress the Falcon-512 FFT from 11,776 variable nodes to 382 without length-4 cycles. Two-iteration Sum-Product BP with candidate pruning and pruned-mass compensation then infers 512-coefficient posteriors from per-limb Hamming-weight leakages in about one minute on a GPU. Under public NTRU verification, we propose Improved DSRNA (I-DSRNA) via row-restricted Kannan sublattice reduction when a trace exposes a single FFT(f), and Joint Quotient-Lattice Decoding (JQLD) unifying Z_q Gaussian elimination, 64-bit Z_q^4 Stern meet-in-the-middle syndrome decoding, and underdetermined modular quotient-lattice LLL reduction when a trace exposes both FFT(f) and FFT(g). In simulations across 100 Falcon-512 keys, our attack on 128-bit Q64.64 achieves 100% recovery down to SNR = 0.40 from 1x FFT(f) and 0.25 from 1x (FFT(f), FFT(g)) under full leakage, and 0.20 under full leakage or 0.50 from memory loads and stores alone for 2x (FFT(f), FFT(g)), with 2:1 scaling on 64-bit Q32.32. On an ARM Cortex-M4 STM32F405 target, exploiting memory loads and stores alone achieves 100% single-trace key recovery across portable C implementations of Q64.64 and Q32.32 and an optimized 96-bit Q32.64 Cortex-M4 implementation.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3703) | 2026-12-30
