---
title: "The Black-Box Complexity of VOLE Pseudorandom Correlation Functions over Fields and Rings"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3690"
summary: "A pseudorandom correlation function (PCF) lets two parties expand short seeds at adaptively chosen indices into correlated randomness. For two-party vector oblivious linear evaluation (VOLE), the send"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

A pseudorandom correlation function (PCF) lets two parties expand short seeds at adaptively chosen indices into correlated randomness. For two-party vector oblivious linear evaluation (VOLE), the sender obtains random mathbf{a},mathbf{b} and the receiver obtains x and mathbf{c}=xmathbf{a}+mathbf{b}, with exposed-seed security. Known symmetric-key constructions use secret replication, evaluating one term per scalar. Over a finite field F_q with x uniform on public XsubseteqF_q, our batch query tradeoff shows that an efficient VOLE-PCF from pseudorandom functions (PRFs) exists in our black-box model if and only if |X| is eventually polynomially bounded, using only sampling access to X. Otherwise, we exclude fixed-length VOLE correlation generators whenever the sender seed and setup query record have an efficiently decodable encoding of at most Llog_2 q-1 bits for L outputs. Over any nonzero finite associative ring R with identity, support size no longer suffices: for any public, efficiently samplable distribution on R, an efficient VOLE-PCF from PRFs exists in our model if and only if an oracle-free uniform PPT algorithm outputs predictions (g,z)in R^2 whose matches xg=z generate (R,+) with overwhelming probability for an independent x. For uniform xin R, this becomes an eventual polynomial bound on min{t:langle gin R:|Rg|le trangle_+=R}, with a decomposition-free construction. Necessity extends to OWFs and doubling PRGs under per-parameter reductions uniform across implementations against query-bounded, locally unbounded distinguishers. Relative to a random length-preserving function and TQBF, PRFs exist almost surely, yet uniform PPT VOLE-PCFs still require polynomial-size, possibly nonuniform, lists with this covering property.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3690) | 2026-12-30
