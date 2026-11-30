---
title: "Cryptanalysis of Checksum-Based Verifiable Homomorphic Encryption"
date: "2026-11-28"
updated: "2026-11-30"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3092"
summary: "Verifiable homomorphic encryption (VHE) enables clients to verify computations performed on encrypted data by untrusted servers. DataSeal (IEEE S&P 2025) proposes a low-overhead approach that embeds s"
last_verified: "2026-11-30"
review_by: "2027-02-28"
stale: false
---

Verifiable homomorphic encryption (VHE) enables clients to verify computations performed on encrypted data by untrusted servers. DataSeal (IEEE S&P 2025) proposes a low-overhead approach that embeds secret checksums into encrypted matrices and verifies their consistency after decryption, without a separate proof system. Its soundness, however, is argued heuristically based on the secrecy of these checksums. In this paper, we present forgery attacks on DataSeal for matrix multiplication, addition, and pointwise squaring. For matrix multiplication and addition, we show that the encrypted checksums, although hidden, still enable a malicious evaluator to construct incorrect outputs that pass verification without recovering the secret verification key. For pointwise squaring, we show that the multiplicative checksum relation, which binds only the product of each column, admits incorrect data matrices constructed without using the encrypted checksum. We then modify DataSeal by keeping the linear checksums private to the client, rather than encrypting and sending them to the server, and by replacing the multiplicative checksum for pointwise squaring with a private linear checksum. We prove the soundness of the modified scheme. For a fixed number of secret verification vectors, the modification preserves DataSeal's asymptotic verification costs, while retaining the original scheme's inherent limitation that verifying pointwise squaring is asymptotically as costly as recomputing it. Finally, we implement the attacks, confirming that the forged outputs pass DataSeal's verification, and measure the client and server costs of the modified construction.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3092) | 2026-11-28
