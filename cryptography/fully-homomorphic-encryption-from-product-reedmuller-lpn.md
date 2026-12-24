---
title: "Fully Homomorphic Encryption from Product Reed–Muller LPN"
date: "2026-12-23"
updated: "2026-12-24"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3557"
summary: "In this paper, we formalize a structured-noise binary learning assumption on public coefficient tables called Product Reed--Muller LPN (PRM-LPN). We show that in restricted views, namely bounded evalu"
last_verified: "2026-12-24"
review_by: "2027-03-24"
stale: false
---

In this paper, we formalize a structured-noise binary learning assumption on public coefficient tables called Product Reed--Muller LPN (PRM-LPN). We show that in restricted views, namely bounded evaluation queries and low-degree polynomial components, PRM-LPN is equivalent to standard binary LPN. When the full Reed--Muller coefficient matrices are public, we do not know how to base PRM-LPN on standard binary LPN. Instead, we provide 1）polynomial-time algebraic attacks on PRM-LPN for odd factor degrees and for a bounded number of noise summands, and 2） evidence for the quasi-polynomial hardness of PRM-LPN for even factor degrees and a polylogarithmic number of summands via a worst-case search to average-case decision reduction and cryptanalysis of standard attacks. Using low-noise binary LPN for fresh encryption and quasi-polynomial PRM-LPN for key switching, we construct public-key homomorphic encryption with a classical evaluator over F_2. Specifically, we have: 1)one-hop leveled homomorphic encryption for arbitrary polynomial depth without circular security, achieving polynomial-time algorithms and sub-polynomial ciphertexts via complexity leveraging, or relaxed efficiency without complexity leveraging where key generation and per-gate evaluation take quasi-polynomial time while encryption, decryption, and ciphertexts remain polynomial, and 2) multi-hop FHE for arbitrary Boolean circuits, achieving polynomial-time algorithms and sub-polynomial ciphertexts via complexity leveraging, either directly by alternating between two primary level keys or via Gentry's bootstrapping, each under circular / key-dependent message (KDM) security of the respective joint PRM-LPN evaluation-key distribution. Our constructions are primarily of theoretical interest, as the concrete parameters required by our current analysis are galactic in scale.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3557) | 2026-12-23
