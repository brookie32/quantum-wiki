---
title: "Adaptively-Secure Weighted Threshold Encryption"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3617"
summary: "Threshold cryptography is a standard paradigm for distributing trust in cryptography. In a weighted threshold encryption scheme, the secret key for a public-key encryption scheme is distributed across"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Threshold cryptography is a standard paradigm for distributing trust in cryptography. In a weighted threshold encryption scheme, the secret key for a public-key encryption scheme is distributed across a group of users. Each user is additionally associated with a weight. Thereafter, anyone can encrypt a message to the group with a target threshold t. Any quorum of users whose total weight is at least t is able to decrypt the ciphertext, while the message should remain computationally hidden from any group of users whose weights total less than t. We are interested in schemes with non-interactive decryption (i.e., any user can decrypt a ciphertext using only their individual secret key to produce a decryption hint) and where the ciphertexts are succinct (i.e., independent of the number of users). Constructing weighted threshold encryption is a challenging problem. All existing constructions with succinct ciphertexts and non-interactive decryption suffer from at least one of two drawbacks: (1) the scheme parameters (e.g., the public key, the user secret keys, or the decryption hints) grow with the magnitude of the weights, so the schemes are limited to polynomial-size weights; or (2) the schemes only satisfy static security, which requires the adversary to declare the set of corrupted users ahead of time. The natural notion of security for threshold encryption is adaptive security, where the adversary can adaptively choose which users to corrupt. Even using heavy tools like witness encryption or indistinguishability obfuscation, we do not have adaptively-secure weighted threshold encryption schemes that can support arbitrary weights (i.e., lambda-bit weights where lambda is a security parameter). We give the first adaptively-secure weighted threshold encryption scheme that supports arbitrary weights and where all scheme parameters have size that is independent of the weights. Our construction relies on sub-exponentially secure witness encryption together with sub-exponential hardness of the plain learning with errors assumption (with a sub-exponential modulus-to-noise ratio). At the heart of our construction is a new technique of using privately-programmable pseudorandom functions to handle adaptive corruptions.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3617) | 2026-12-24
