---
title: "One-Way-to-Hiding with Linear Query Depth and Single-Copy Quantum Inputs"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3664"
summary: "One-way-to-hiding (O2H) theorems turn any quantum adversary that notices a random oracle H being reprogrammed to G on a hidden set S into an algorithm that finds a point of S. Standard semi-classical "
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

One-way-to-hiding (O2H) theorems turn any quantum adversary that notices a random oracle H being reprogrammed to G on a hidden set S into an algorithm that finds a point of S. Standard semi-classical O2H loses a factor sqrt{d} in the adversary's query depth d, while recent depth-removing reductions assume classical re-preparable inputs, risk exponential worst-case runtime, or rely on quantum random-access memory (QRAM). We eliminate this advantage-side depth loss in strict worst-case polynomial time, without QRAM, using a single copy of an unknown mixed, entangled input. For a reversible adversary with distinguishing gap arepsilon, depth d, and q queries: given parallel access to H and G (where S is their disagreement set, or any superset with membership), we extract a point of S with probability at least arepsilon/4 (a linear security loss) at depth O(dsqrt{log 2d}) and only O(sqrt{log 2d}) circuit passes. Given only H and membership in S, we achieve optimal O(d) depth and O(q) queries (matching a new Omega(dq) depth-query product lower bound), with detection probability at least arepsilon^2/8 (recovering a unique element with the same probability), or arbitrary-set extraction at probability at least arepsilon^2/16 and depth O(dsqrt{log 2d}). Under predetermined classical-oracle schedules, these yield linear-loss INDext{-CCA} bounds for mathsf{U}-family KEMs and a QRAM-free factor-8 proof for Cash-Kiltz-Shoup NIKE; online timing remains open.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3664) | 2026-12-30
