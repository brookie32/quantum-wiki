---
title: "Airlock: Maliciously Secure Two-Party Decapsulation for Unmodified ML-KEM"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3563"
summary: "Long-lived ML-KEM keys protect stored data, key hierarchies and long-term recipients, so they call for dual control: two parties that must both cooperate to decapsulate. NIST's call for threshold sche"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Long-lived ML-KEM keys protect stored data, key hierarchies and long-term recipients, so they call for dual control: two parties that must both cooperate to decapsulate. NIST's call for threshold schemes deems threshold decapsulation of ML-KEM impractically expensive. The only published protocol for unmodified ML-KEM tolerates only passive corruption, needs a trusted dealer and runs hundreds of sequential rounds. Making it actively secure is not a matter of adding MACs, because the key cannot be retired after a failed check. We present Airlock, a two-server protocol for unmodified FIPS 203 decapsulation that is secure against a malicious server. The requester receives exactly the FIPS 203 output, including implicit rejection, and neither server learns whether a ciphertext was valid. Airlock needs three messages between the servers. It garbles decryption and re-encryption at one server and the comparison and rejection hash at the other, with linear algebra on authenticated shares in between. Each batch of queries runs a fresh instance whose inputs are bound to the public key by a single-bit check, so that every abort ends one instance and never endangers the key. Simpler designs fall to concrete attacks: a shifted share, a flipped validity bit or a rolled-back mask recovers an ML-KEM-768 key with between 3 and 5,890 queries. For ML-KEM-768, Airlock answers a query in 60 ms at a 35 ms round-trip time, with 40 MB of preprocessing and 0.75 MB online per query, 64x faster than the passive protocol at the same round-trip time and 7x cheaper than garbling the whole decapsulation. Our C implementation includes AVX2, AVX-512 and NEON kernels and a post-quantum setup. We evaluate it for all three parameter sets on x86 and Arm, and for ML-KEM-768 across cloud regions.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3563) | 2026-12-23
