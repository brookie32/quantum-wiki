---
title: "Predicate Inner Product Functional Encryption from Ring Learning with Errors"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3632"
summary: "Functional encryption (FE) enables fine-grained access control over encrypted data, allowing a user to compute specific functions of a plaintext while learning nothing beyond the intended output. In t"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

Functional encryption (FE) enables fine-grained access control over encrypted data, allowing a user to compute specific functions of a plaintext while learning nothing beyond the intended output. In this work, we propose ring-LWE (RLWE)-based constructions of predicate encryption (PE) and predicate inner-product functional encryption (P-IPFE) by adapting the LWE-based constructions of Wang et al. (PKC 2025) to the ring setting. Our contributions are threefold. First, we construct an inner-product functional encryption (IPFE) scheme from RLWE supporting inner products modulo a prime p, obtained by lifting the stateful LWE-based scheme of Agrawal et al. (CRYPTO 2016) to the ring setting. We prove adaptive-indistinguishability-based security under the multi-hint extended RLWE assumption, which is as hard as RLWE, and obtain the first simulation-secure IPFE from RLWE via a generic compiler. Second, we construct the first (Q, mathsf{poly}) attribute-hiding predicate encryption scheme from RLWE for bounded-depth Boolean circuits. Compared with Wang et al., its secret keys are smaller by a factor nlog q, and both the attribute encoding and the payload of its ciphertexts are more compact. Third, we propose the first RLWE-based P-IPFE scheme, achieving (Q, mathsf{poly})-selective simulation security in the bounded collusion model. Its security proof reduces directly to RLWE, which lets us encrypt the attribute only once instead of twice as in Wang et al., and its attribute encoding inherits the compactness of our PE. All constructions provide post-quantum security.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3632) | 2026-12-25
