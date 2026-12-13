---
title: "Matrix-Native Bootstrapping for Matrix-Native Fully Homomorphic Encryption"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3331"
summary: "The Gentry-Lee (GL) fully homomorphic encryption scheme natively supports batched matrix operations, making it attractive for matrix-intensive applications. In the CKKS setting, SHIP demonstrated that"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

The Gentry-Lee (GL) fully homomorphic encryption scheme natively supports batched matrix operations, making it attractive for matrix-intensive applications. In the CKKS setting, SHIP demonstrated that bootstrapping can be reorganized into a shallow and highly parallelizable computation, laying the foundation for low-depth bootstrapping in GL. However, the existing low-depth GL bootstrapping method largely leaves GL's native matrix-processing capability untapped: its dominant stage applies SHIP's secret-dependent blind rotation independently to each ciphertext slice. We present mathsf{AirShip}, a low-depth bootstrapping method tailored to GL that batches blind rotations across all slices using GL's native matrix operations. This design substantially reduces bootstrapping cost while exposing additional parallelism. We further introduce ring-aware optimizations for the main supporting operations: key switching, number-theoretic transforms (NTTs), and slot-to-coefficient conversion. mathsf{AirShip} achieves speedups of 8.03imes-12.32imes over the prior low-depth method across the evaluated parameter sets. On a single GPU, it takes 118,ms to bootstrap a ciphertext containing sixteen 256imes256 complex matrices.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3331) | 2026-12-12
