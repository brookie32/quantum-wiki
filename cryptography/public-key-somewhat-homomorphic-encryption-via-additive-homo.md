---
title: "Public-Key Somewhat Homomorphic Encryption via Additive Homomorphism and Codes"
date: "2026-12-19"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3480"
summary: "Somewhat homomorphic encryption (SHE) allows anyone to evaluate restricted functions on encrypted data, while keeping the evaluated ciphertext short. In this work, we ask what can be achieved from cod"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Somewhat homomorphic encryption (SHE) allows anyone to evaluate restricted functions on encrypted data, while keeping the evaluated ciphertext short. In this work, we ask what can be achieved from coding assumptions together with additively homomorphic encryption, without lattices or obfuscation. We give two constructions. 1. Compact SHE for Fixed-Degree Polynomials. We obtain compact public-key SHE for Boolean polynomials of any fixed degree from dense binary LPN with low noise and compact XOR-homomorphic encryption (such as Goldwasser–Micali under quadratic residuosity).If the underlying XOR-homomorphic scheme has ciphertext length L_A(lambda), the evaluated ciphertext has length O(lambda L_A(lambda)), independently of the number of inputs and the polynomial being evaluated. 2. Compact SHE for Growing-Degree Polynomials. Extending the sparse-LPN based symmetric-key SHE of Corrigan-Gibbs, Henzinger, Kalai, and Vaikuntanathan (Eurocrypt 2025) to the public-key setting, we obtain compact public-key SHE for polynomials over a large prime field with polynomially many monomials and degree up to Theta(loglambda/logloglambda). The evaluated ciphertext has length O(lambda^3), independently of the number of inputs and the polynomial being evaluated. Security relies on sparse LPN, decisional composite residuosity (for Paillier encryption), and a new hidden-basis sparse-sum pseudorandomness assumption, for which we provide a preliminary cryptanalysis.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3480) | 2026-12-19
