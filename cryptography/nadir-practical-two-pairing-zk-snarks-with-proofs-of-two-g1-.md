---
title: "NADIR: Practical Two-Pairing zk-SNARKs with Proofs of Two G_1 Elements and One Field Element"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3611"
summary: "We present NADIR, a publicly verifiable zk-SNARK for square rankmbox{-}1 constraint systems (SR1CS). A proof consists of two G_1 elements and one field element and requires only two pairings to verify"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

We present NADIR, a publicly verifiable zk-SNARK for square rankmbox{-}1 constraint systems (SR1CS). A proof consists of two G_1 elements and one field element and requires only two pairings to verify. On BLS12mbox{-}381, proofs take 128 bytes, compared with 192 bytes for Groth16, 176 bytes for Polymath, and 160 bytes for PARI. On BN254, NADIR takes 96 bytes and the others take 128 bytes. NADIR has a constant-size verification key and a quasilinear prover for SR1CS. To reduce the proof size, we merge the quotient term with one of the witness polynomials, reducing the proof's field elements from two to one. We further modify the polynomial opening to reuse existing commitment keys, saving one pairing. Under the (2N+3)-power discrete logarithm assumption, where N is the number of constraints, NADIR is knowledge sound in the algebraic group model with oblivious sampling and the random oracle model, and strongly simulation-extractable when the random oracle is programmable. It is perfectly complete and perfectly zero-knowledge in the non-programmable random oracle model. Assuming 3SAT notin SIZE(2^{n^c}) for some constant 0<c<1, where n is the input bit length, we prove that NADIR achieves the minimum proof size on both curves within a class of pairing-equation SNARKs over Type-III (asymmetric) pairings with constant-size verification keys, generic-group soundness, and negligible completeness error before Fiat--Shamir. On squaring chains, our Rust implementation reduces single-core proving time by 10--15% relative to PARI and 34--38% relative to Groth16. With four public inputs, verification takes less than 1,ms on both curves. On Ethereum, the BLS12mbox{-}381 verifier reduces gas costs by 14% relative to PARI.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3611) | 2026-12-24
