---
title: "Rep8: Streamlined representation of Curve25519's large prime-order subgroup"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3569"
summary: "Groups of order hℓ, where h ∈ {4,8} and ℓ is a large prime, naturally appear in elliptic-curve cryptography using Montgomery curves or (twisted) Edwards curves. For example, the rational points on the"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Groups of order hℓ, where h ∈ {4,8} and ℓ is a large prime, naturally appear in elliptic-curve cryptography using Montgomery curves or (twisted) Edwards curves. For example, the rational points on the widely used Curve25519 elliptic curve are a group of order 8ℓ. This paper revisits the design space of encoding mechanisms for the order-ℓ subgroups of these elliptic-curve groups. In particular, this paper improves upon the Ristretto encoding of this subgroup for Curve25519. This paper's Rep8 encoding is conceptually simpler, allows more concise code, and allows faster computations.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3569) | 2026-12-23
