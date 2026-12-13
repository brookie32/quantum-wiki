---
title: "Improved Differential-Linear Cryptanalysis for ARX Ciphers using a Probabilistic Truncated Approach"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3319"
summary: "Automating Differential-Linear (DL) cryptanalysis, which combines differential and linear techniques, on ARX (Addition-Rotation-XOR) primitives is difficult because carry propagation through modular a"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Automating Differential-Linear (DL) cryptanalysis, which combines differential and linear techniques, on ARX (Addition-Rotation-XOR) primitives is difficult because carry propagation through modular addition rapidly destroys deterministic truncated-difference information. We introduce a probabilistic truncated differential model that mitigates this loss by identifying eligible carry chains-configurations in which initially unknown carries can be resolved to concrete values at a quantified probability cost. This enables longer truncated differentials for the upper part of DL distinguishers. Building on the exact DL correlation framework of Niu et al., we derive a corollary for modular addition with truncated input differences, allowing partially unknown operands to be priced within the middle DL transition. We encode truncated differential propagation, middle DL transitions, and linear approximations into a heterogeneous constraint-programming model, enabling fully automated search for DL distinguishers on ARX designs. Using an implementation based on CLAASP, we obtain improved DL distinguishers for Speck48/96 and Speck64/128 (12 and 13 rounds), Alzette (14 rounds), extend the best known Chaskey distinguisher by half a round to 7.5 rounds, and present the first 7-round distinguisher for SipHash. We experimentally validate the distinguishers on GPUs and further observe that a previously reported 14-round Alzette distinguisher does not exhibit statistically significant correlation under our evaluation.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3319) | 2026-12-11
