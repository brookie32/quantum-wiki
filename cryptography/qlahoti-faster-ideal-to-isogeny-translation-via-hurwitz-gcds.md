---
title: "Qlahoti: Faster Ideal-to-Isogeny Translation via Hurwitz GCDs"
date: "2026-12-31"
updated: "2027-01-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3721"
summary: "Ideal-to-isogeny translation is a fundamental building block of isogeny-based protocols. The current state-of-the-art approach is the Qlapoti framework, which finds two quaternion elements in a given "
last_verified: "2027-01-01"
review_by: "2027-04-01"
stale: false
---

Ideal-to-isogeny translation is a fundamental building block of isogeny-based protocols. The current state-of-the-art approach is the Qlapoti framework, which finds two quaternion elements in a given ideal and derives two one-dimensional isogenies that can be embedded into a two-dimensional isogeny Phi of smooth degree. The target isogeny can then be efficiently evaluated through Phi. Although several improved variants of Qlapoti have recently been proposed, the computation of the resulting two-dimensional isogeny remains the main efficiency bottleneck. In this paper, we introduce a new ideal-to-isogeny translation algorithm called Qlahoti. Instead of searching for the coefficients of two quaternion elements as in Qlapoti, Qlahoti reformulates the underlying norm equation in terms of several quantities encoding the relevant norm, inner-product and determinant information. These quantities are searched using a two-dimensional lattice, while the corresponding quaternion coefficients are subsequently recovered through a right greatest common divisor computation in the Hurwitz order. This reformulation optimizes the required degree of the two-dimensional isogeny. Under suitable heuristic assumptions, we obtain a target degree of size O(p^{3/4}), compared with the roughly O(p) in Qlapoti. We integrate Qlahoti into SQIsign and compare it with Qlapoty. The experiment results show that Qlahoti yields norm-equation solver-level speedups of 1.96imes-6.23imes. The complete implementation achieves 1.23imes-1.68imes speedups in key generation and 1.13imes-1.39imes speedups in signing.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3721) | 2026-12-31
