---
title: "Credential-Authorized Transparency Dictionaries from Native ECDSA P-384 Folding"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3334"
summary: "Transparency dictionaries publish security-critical bindings, usually from identifiers to public keys. Messaging services, for example, use them to advertise the end-to-end encryption public keys boun"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Transparency dictionaries publish security-critical bindings, usually from identifiers to public keys. Messaging services, for example, use them to advertise the end-to-end encryption public keys bound to user phone numbers. Recent constructions succinctly prove lookup correctness and consistency across dictionary states. Yet a malicious operator can bind an identifier to a key of its choice, impersonating its owner while producing valid proofs. We propose a credential-authorized transparency dictionary in which an external issuer certifies bindings and holders sign every write. One succinct Incrementally Verifiable Computation (IVC) proof certifies authorization for the entire write history, with verification cost independent of its length. To support ECDSA-signed credentials such as those in European Digital Identity (EUDI) Wallets, we introduce Jerry-384, a cycle partner for Tom-384 that enables native P-384 point arithmetic in Nova IVC (CRYPTO '22). Adjusting for recursion overhead, native ECDSA P-384 signature verification is 36× faster on CPU and 195× faster on GPU than emulation on Nova's Pallas/Vesta cycle. Using a mobile document (mdoc) credential, our GPU-accelerated prototype completes a dictionary write in 103 ms. Readers verify a checkpoint in 555 ms and then verify membership lookups against it in 516 µs.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3334) | 2026-12-12
