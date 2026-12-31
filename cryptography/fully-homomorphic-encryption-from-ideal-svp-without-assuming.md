---
title: "Fully Homomorphic Encryption from Ideal-SVP without Assuming Circular Security"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3704"
summary: "In the first construction of fully homomorphic encryption (FHE), Gentry (STOC 2009) introduced bootstrapping, a technique for refreshing a ciphertext by homomorphically evaluating the decryption circu"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

In the first construction of fully homomorphic encryption (FHE), Gentry (STOC 2009) introduced bootstrapping, a technique for refreshing a ciphertext by homomorphically evaluating the decryption circuit using an encrypted secret key. In applying this technique, Gentry assumed circular security, namely, that publishing an encryption of the secret key under itself preserves security. While Canetti, Lin, Tessaro, and Vaikuntanathan (TCC 2015) showed a way to circumvent this assumption using indistinguishability obfuscation, a simpler, more direct construction of FHE without assuming circular security, for example from the hardness of a lattice problem alone, has remained elusive. In this work, we construct FHE solely from the quantum hardness of approximate Ideal-SVP without assuming circular security. Our construction follows Gentry's bootstrapping blueprint and is essentially the scheme of Fan and Vercauteren (ePrint 2012). Our main technical contribution is a reduction from Ideal-SVP to Ring-LWE with the evaluation key of our scheme as auxiliary information, building on the approach of Lyubashevsky, Peikert, and Regev (Eurocrypt 2010). The reduction exploits total ramification by pairing a power-of-two cyclotomic ring with a power-of-two modulus.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3704) | 2026-12-30
