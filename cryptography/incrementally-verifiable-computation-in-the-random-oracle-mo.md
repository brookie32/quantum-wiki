---
title: "Incrementally Verifiable Computation in the Random Oracle Model"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3552"
summary: "Incrementally verifiable computation (IVC), introduced by Valiant (2008), allows a verifier to check a long computation without replaying it. At each step, the prover updates a short proof that the cu"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

Incrementally verifiable computation (IVC), introduced by Valiant (2008), allows a verifier to check a long computation without replaying it. At each step, the prover updates a short proof that the current state is reachable from the initial state. Valiant asked whether IVC is possible in the random oracle model (ROM). He proposed a construction that recursively composes proofs of knowledge. Instantiating it with the computationally sound proofs of Micali (2000) would require a non-black-box use of the random oracle. This approach was later ruled out in the ROM. More generally, Valiant's conjecture states that IVC for deterministic computations (IVC for P) is impossible in the ROM. We disprove this conjecture by giving the first construction of IVC for P from a random oracle alone. We also implement our construction. On iterated SHA-256, our implementation is competitive with existing IVC implementations. What about IVC for NP? Here the prover receives a local witness at each step. Assuming one-way functions exist, we rule out IVC for NP with black-box knowledge soundness in the ROM. This leaves open whether IVC for NP with ordinary soundness is possible.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3552) | 2026-12-22
