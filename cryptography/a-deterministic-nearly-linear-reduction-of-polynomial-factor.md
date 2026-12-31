---
title: "A Deterministic Nearly Linear Reduction of Polynomial Factorization over Arbitrary Finite Fields to Prime Fields"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3699"
summary: "Polynomial factorization over finite fields is a fundamental problem in computational algebra with important applications in cryptography and coding theory. We study the deterministic complexity of re"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Polynomial factorization over finite fields is a fundamental problem in computational algebra with important applications in cryptography and coding theory. We study the deterministic complexity of reducing complete factorization of univariate polynomials over an arbitrary explicitly presented finite field to complete factorization of squarefree polynomials over its underlying prime field. Prior reductions and recent uniform deterministic polynomial-time factorization algorithms over prime fields and their extensions leave open whether arbitrary extension fields reduce to prime fields with nearly linear overhead across all parameters. In this work, we obtain a single uniform deterministic reduction that uses nearly linear additional bit operations in the input bit size outside the oracle, while keeping the total degree of all prime-field queries—including all auxiliary-field construction queriess—bounded by the prime-field coordinate dimension times a sixth power of its logarithm. To achieve this, we develop a scalar projection method that recovers and certifies irreducible factors even in the presence of collisions. We prove that in each round, among logarithmically many deterministically constructed projections, one always recovers at least half the degree of the remaining squarefree polynomial. Consequently, for every fixed exponent at least one, any uniform deterministic prime-field factorization bound transfers with the same exponent up to a subpolynomial factor to all explicitly presented finite fields; in particular, deterministic nearly linear factorization over prime fields is equivalent to deterministic nearly linear factorization over all explicit finite fields.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3699) | 2026-12-30
