---
title: "Wrap-Around Attacks on Private Neural Network Inference"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3508"
summary: "Deep neural network parameters represent valuable intellectual property, and preventing their black-box extraction from cloud inference services is a central problem in security and cryptography. In p"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Deep neural network parameters represent valuable intellectual property, and preventing their black-box extraction from cloud inference services is a central problem in security and cryptography. In plaintext inference, C^infty-smooth activation functions such as GELU eliminate the piecewise-linear kinks exploited by classical extraction attacks, and modest output perturbations further degrade high-order differential attacks. To protect client inputs, cloud services adopt hybrid private inference protocols combining homomorphic encryption (HE) and maliciously secure two-party computation (2PC). Existing cryptographic security proofs guarantee that these protocols faithfully realize an ideal finite-ring arithmetic functionality F_{ring}, yet implicitly assume that F_{ring} shares the same confidentiality boundary as the real-valued plaintext functionality F_{R}. We reveal a counterintuitive vulnerability: the finite-modulus boundary semantics introduced for encrypted arithmetic—including slot-wise modular wrap-around over Z_p in BFV/2PC and bottom-modulus polynomial coefficient overflow over R_{q_0} in CKKS—reintroduce perfectly flat, zeroth-order hyperplane discontinuities into C^infty-smooth neural networks. Even when the server deploys smooth activations, maliciously secure hybrid protocols, and bounded output noise, a black-box client can recover weight directions, biases, and signs layer by layer under a unified ring interval shared across all hidden layers. We formalize three geometric and algebraic bounds governing deep layer-by-layer peeling, achieve full-network recovery on multi-layer smooth feedforward networks, and show that the positive-scale invariance of Pre-LN enables direct first-layer extraction on a pretrained Vision Transformer. Empirical validation on real Microsoft SEAL (BFV and Slot-CKKS) backends and noisy oracles demonstrates that finite-ring arithmetic semantics constitute a severe leakage channel independent of protocol security.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3508) | 2026-12-21
