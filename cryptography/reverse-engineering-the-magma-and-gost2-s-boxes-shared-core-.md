---
title: "Reverse-Engineering the Magma and GOST2 S-Boxes: Shared-Core Construction and Linear-Structure Regressions"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3602"
summary: "Russia's block-cipher standard GOST R 34.12-2015 defines Kuznyechik and the 64-bit Feistel cipher Magma (RFC 8891). While Kuznyechik's 8-bit S-box has been reverse-engineered, Magma's eight 4-bit S-bo"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Russia's block-cipher standard GOST R 34.12-2015 defines Kuznyechik and the 64-bit Feistel cipher Magma (RFC 8891). While Kuznyechik's 8-bit S-box has been reverse-engineered, Magma's eight 4-bit S-boxes Pi'_0, ots, Pi'_7 (id-tc26-gost-28147-param-Z) were published solely as opaque lookup tables. We show that all eight Magma S-boxes and both 2-GOST / GOST2 S-boxes share an undocumented asymmetric Optimal_S9 (|Aut| = 1) construction: all ten share a canonical output origin (a_k = 0), satisfy GOST2_1(x) = Pi'_7((11 - x) mod 16), and across the nine independent tables (dropping the deterministic transform GOST2_1) obey tight output-matrix constraints (S_{4032} and the exploratory family L_{576}, with 8 of 9 in F_{120}), while input layers (B_k, b_k) exhibit no basis-minimized XOR compression. Under an i.i.d. uniform optimal null, our exact class-sum bound yields 3.611 imes 10^{-15} (k = 8, Magma) and 3.134 imes 10^{-17} (k = 9, adding GOST2_2), tightening to 4.943 imes 10^{-18} and 8.582 imes 10^{-21} with S_{4032} (and 2.330 imes 10^{-22} to 5.783 imes 10^{-26} for the post-hoc family L_{576}). Unlike Russia's 2006 CryptoPro-B, C, and D sets (24 of 24 with #LS = 0, each spanning 3 to 5 optimal classes with no common Optimal_S13 output origin inside any set), Magma's construction introduces probability-1 round invariants, a 3-S-box resonance cycle, measurable single-key differential-linear regressions through 15 rounds, and local fault/side-channel weaknesses, while structural evidence favors an engineering shortcut over a deliberate backdoor.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3602) | 2026-12-24
