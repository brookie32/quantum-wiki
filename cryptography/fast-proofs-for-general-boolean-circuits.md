---
title: "Fast Proofs for General Boolean Circuits"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3707"
summary: "We construct two new public-coin arguments for the satisfiability of general Boolean circuits, both based on new permutation checks. Assuming the existence of collision-resistant hash functions comput"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

We construct two new public-coin arguments for the satisfiability of general Boolean circuits, both based on new permutation checks. Assuming the existence of collision-resistant hash functions computable by linear-size Boolean circuits, we obtain: 1. An interactive argument with constant soundness error for Boolean circuits of size lambda^{5/2}le nleext{poly}(lambda), with a verifier of size lambdadot ext{polylog}(n) and a prover of size O(n). The protocol requires a public, reusable preprocessing phase of size O(n^{1+gamma}), for any desired constant gamma>0. This improves over the prior work of Ron-Zewi and Rothblum (JACM'25), which requires linear verification. 2. An interactive argument with negligible soundness error for Boolean circuits of size ell^3le nle ext{poly}(lambda) (where ell=Theta(lambda) is the field extension degree), with a prover of size n log(n) dot ext{polylog}(lambda) and a verifier of size ext{poly}(lambda,log n). The prior state of the art, due to Holmgren and Rothblum (CRYPTO'22), achieves an n dot ext{polylog}(lambda)-size prover, but only for structured computations; for general circuits, the best known prover has size O(n lambda), which is worse for sufficiently large lambda. The first protocol relies on new techniques for handling commitments to large but sparse messages. The second protocol uses new techniques for evaluating base-field polynomials at an extension-field point.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3707) | 2026-12-30
