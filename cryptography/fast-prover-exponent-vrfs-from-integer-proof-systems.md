---
title: "Fast Prover Exponent VRFs from Integer Proof Systems"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3318"
summary: "Exponent Verifiable Random Functions (eVRFs), recently formalized by Boneh et al. (EUROCRYPT '25), allow a prover to certify that a pseudorandom nonce was derived deterministically while keeping its d"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Exponent Verifiable Random Functions (eVRFs), recently formalized by Boneh et al. (EUROCRYPT '25), allow a prover to certify that a pseudorandom nonce was derived deterministically while keeping its discrete logarithm private. Boneh et al. showed how eVRFs enable a range of applications across threshold cryptography, justifying its study as a primitive in its own right. Unfortunately, the nature of the problem is such that it requires combining modes of computation that thus far have not seen a native match in terms of proof machinery---PRF evaluation and exponentiation of the output---resulting in a variety of approaches with different tradeoffs. In this work, we develop an approach to minimize proving time by using a PRF with native elliptic curve scalar compatible outputs, with a novel approach to its proof of correct evaluation. We present an eVRF based on a large-output Learning With Rounding (LWR) based PRF and specialized arguments over the integers instantiated with groups of unknown order (here, class groups). Our design treats the rounding step directly as an integer relation, avoiding the non-native finite-field arithmetic incurred by generic proof systems. To support this approach, we develop honest-verifier statistical zero-knowledge arguments for quadratic relations among commitments in groups of unknown order. The protocols preserve the algebraic structure needed by fingerprinting-based integer arguments while hiding the witness through committed cross terms. Our eVRF implementation produces evaluation proofs in 147 ms using conservative 3072-bit class group parameters, improving significantly on prior eVRFs evaluated on the same platform. Although individual verification is comparatively expensive, it is amenable to batching, which reduces its amortized cost to 75 ms per proof for batches of 1000. Our implementation also shows good scaling with the number of threads, with amortized prover and verifier times decreasing to 70 ms and 12 ms respectively at 12 threads. An optimized variant, secure under an additional key-relation hardness assumption, further reduces proving time to 132 ms.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3318) | 2026-12-11
