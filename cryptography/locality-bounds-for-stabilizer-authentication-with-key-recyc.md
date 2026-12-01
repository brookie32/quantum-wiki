---
title: "Locality Bounds for Stabilizer Authentication with Key Recycling"
date: "2026-11-29"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3109"
summary: "We study stabilizer-based quantum authentication with key recycling under locality constraints, where the original secret code-selection key is returned upon acceptance. We show that if each stabilize"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

We study stabilizer-based quantum authentication with key recycling under locality constraints, where the original secret code-selection key is returned upon acceptance. We show that if each stabilizer generator acts on at most (w) of (N) physical qubits, the composable distinguishing error for the joint message-and-key output is at least (igl(1+sum_{j=1}^{w}3^jinom{N}{j}igr)^{-1}), regardless of the code family or selector distribution. Moreover, for every fixed code rate (Rin(0,1)), we prove that this bound is asymptotically tight in the exponent: the optimal error satisfies (-log_2xi_*(N,w;R)=Theta_R(wlog_2(eN/w))) for all (w_0(R)le wle N). We also give polynomial-time constructions with positive rate, linear distance, and code-selection keys of length (O(wlog N)), achieving authentication error (2^{-Omega(wlog N)}) in the logarithmic-locality regime. Finally, we establish a tight rank-dependent bound for simultaneous ciphertext authentication using a shared code selector and independent Pauli masks. These results characterize the locality–security tradeoff for composable key recycling and distinguish it from the guarantees provided by ordinary purity testing.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3109) | 2026-11-29
