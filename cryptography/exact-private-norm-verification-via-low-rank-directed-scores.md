---
title: "Exact Private Norm Verification via Low-Rank Directed Scores"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3335"
summary: "Two servers holding additive shares over a prime field must decide whether a vector of centered integers lies in a Euclidean ball. A squared norm computed in the field can wrap around and admit an inv"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Two servers holding additive shares over a prime field must decide whether a vector of centered integers lies in a Euclidean ball. A squared norm computed in the field can wrap around and admit an invalid vector. We give a direct test that needs no separate wraparound detector. Each server maps its share to an integer point on a grid. An asymmetric correction recovers the exact squared distance for small coordinates and assigns a nonnegative score above the budget to every oversized coordinate. The sum decides the integer predicate for every sharing. We prove a tight trade-off between mixed rank and score range for real pointwise separators. The planar construction gives one joint product per coordinate and a logarithmic number of slack products. A fully linear proof checks the resulting quadratic relation. We prove validity against malicious clients and content privacy against one active verifier in separate experiments. At 1.69 million coordinates, the paired median online speedups over tuned native PINE adapters were 2.08×, 2.32× and 8.76× on one host. A common-engine comparison isolates the effects of representation and layout. A fixed-input budget sweep shows why the time advantage need not extend to communication.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3335) | 2026-12-12
