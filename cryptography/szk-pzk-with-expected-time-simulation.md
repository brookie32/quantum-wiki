---
title: "SZK = PZK with Expected-Time Simulation"
date: "2026-12-23"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3600"
summary: "We prove that statistical and perfect zero knowledge coincide when the simulator is allowed to run in expected polynomial time. Our result is unconditional and settles the three-decade-old mathsf{SZK}"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

We prove that statistical and perfect zero knowledge coincide when the simulator is allowed to run in expected polynomial time. Our result is unconditional and settles the three-decade-old mathsf{SZK} versus mathsf{PZK} question under the original expected-time convention of Goldwasser, Micali, and Rackoff. Concretely, for every problem in mathsf{SZK}, we construct a public-coin proof system with exponentially small completeness and soundness errors. On yes instances, our black-box simulator never reports failure and exactly reproduces the view of any verifier, even a computationally unbounded one. For every polynomial-time verifier, every fixed moment of the simulator's running time is polynomially bounded on every input. We leave open whether mathsf{SZK}=mathsf{PZK} also holds with strict polynomial-time simulation. Our key step is to make the statistically hiding instance-dependent commitments of Ong and Vadhan perfectly hiding. We allow the sender to run in expected polynomial time and honest openings to fail with exponentially small probability. The sender performs an expensive computation on an exponentially small fraction of its random tapes. On yes instances, this correction cancels the residual dependence of the commit transcript on the committed bit for all receivers simultaneously.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3600) | 2026-12-23
