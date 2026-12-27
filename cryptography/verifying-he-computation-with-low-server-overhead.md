---
title: "Verifying HE Computation with Low Server Overhead"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3628"
summary: "A client that outsources a computation on CKKS-encrypted data cannot check whether the server computed it correctly. Existing schemes for CKKS have the server prove the evaluation, which takes several"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

A client that outsources a computation on CKKS-encrypted data cannot check whether the server computed it correctly. Existing schemes for CKKS have the server prove the evaluation, which takes several times longer than the evaluation itself. We check each step of the evaluation against the operation that it should perform on the messages, without a proof system. The client tracks additions, multiplications and automorphisms exactly at a few hundred random NTT coordinates. For rescaling, bootstrapping and some key switches, the server commits to the outputs, and the client decrypts random combinations of their errors with the secret key and checks that they are small. The client does not follow the operations inside these steps, so the protocol depends only on a bound on their error and not on the algorithm that an HE library uses for them. If the client accepts, each of these steps added at most about 2^{9.5} to 2^{14.7} times its honest error. The server only commits to intermediate ciphertexts of the evaluation and forms a few random combinations of them, so it does little extra work. We implement the protocol with Lattigo and test it at N = 2^{16} on polynomial evaluation, a matrix-vector product and synthetic rotation-heavy layers. The server spends at most 48% more time than an unverified evaluation with the same parameters, and the client receives 40 to 289 MB and verifies in at most 369 ms.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3628) | 2026-12-25
