---
title: "Homomorphic Ciphertext--Ciphertext Matrix Multiplications with Optimal Asymptotic Key-Switching Complexity"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3706"
summary: "Matrix multiplication is a fundamental operation in applications of homomorphic encryption (HE). In slot-encoded HE schemes, such as BGV, BFV, and CKKS, matrix multiplication performance is largely go"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Matrix multiplication is a fundamental operation in applications of homomorphic encryption (HE). In slot-encoded HE schemes, such as BGV, BFV, and CKKS, matrix multiplication performance is largely governed by the cost of key-switching operations, including rotations and relinearizations. For a ciphertext–ciphertext multiplication of two (n × n) matrices, existing algorithms achieve O(log n) rotations under low slot utilization, where there are O(n³) slots in a ciphertext. However, under high slot utilization, where there are O(n²) slots in a ciphertext, the best known algorithms require O(n) rotations. Whether sublinear key-switching complexity under high slot utilization is achievable remains an open question. In this work, we establish the optimal asymptotic key-switching complexity of Θ(n^(2/3)) for matrix multiplication under high slot utilization. Building upon bicyclic encodings, we present the first construction requiring O(n^(2/3)) key switches and O(n) multiplications with a multiplicative depth of one. We complement this construction with a general lower-bound proof of Ω(n) multiplications and Ω(n^(2/3)) total key switches under high slot utilization. We further extend our lower bound analysis to ciphertext–plaintext multiplication, providing, to our knowledge, the first lower bounds on key switching in this regime. We implement our approach and measure latency reductions of 30.8% and 20.1% and key-switch reductions of 35.4% and 25.8% relative to the state-of-the-art work, Tricycle, for (99 × 100) × (100 × 101) and (125 × 126) × (126 × 127), respectively.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3706) | 2026-12-30
