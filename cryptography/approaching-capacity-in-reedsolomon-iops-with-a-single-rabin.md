---
title: "Approaching Capacity in Reed–Solomon IOPs with a Single Rabin Fingerprint"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3494"
summary: "Succinct interactive oracle proofs frequently batch many committed Reed–Solomon words into a single verification check to ensure proper and extractable encoding. Classical analyses frame this step as "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Succinct interactive oracle proofs frequently batch many committed Reed–Solomon words into a single verification check to ensure proper and extractable encoding. Classical analyses frame this step as a proximity test at a prescribed radius and seek to minimize the number of spot checks the verifier must perform. To go beyond the unique-decoding radius for codes, many protocols use out-of-domain (OOD) sampling. After committing, the prover sends an evaluation of each witness polynomial at a verifier-chosen random point before the batching challenge is revealed. Our principal contribution is to generalize this technique through Rabin polynomial fingerprinting. Evaluating a polynomial at a point ζ amounts to taking its remainder modulo X−ζ. We replace this linear modulus with a random irreducible polynomial of higher degree. By applying this technique to Polygero and exploiting its polynomial challenges, we show how the verifier can obtain a single fingerprint of the prover’s combined response, regardless of the number of words being batched. This yields straight-line witness extraction beyond the Johnson radius, asymptotically approaching the Reed–Solomon capacity radius on arbitrary evaluation domains. In our benchmarks, response fingerprinting reduces prover communication by over 40% in the best case compared with our one-shot instantiation of DEEP Revisited.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3494) | 2026-12-21
