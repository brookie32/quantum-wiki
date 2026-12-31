---
title: "Trust, but Verify! Proofs of Authorized Data Lineage in Two-layer Exchange-assisted Data Marketplaces"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3667"
summary: "Exchange-assisted data marketplaces play a pivotal role in unleashing the economic value of data through a two-layer trading paradigm: in the primary layer, data brokers purchase raw datasets from mul"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Exchange-assisted data marketplaces play a pivotal role in unleashing the economic value of data through a two-layer trading paradigm: in the primary layer, data brokers purchase raw datasets from multiple sellers under the supervision of an exchange; in the secondary layer, brokers process these datasets into value-added data products (e.g., analytics or APIs) for potential buyers. However, a profit-driven broker may derive products from unauthorized datasets or falsify computation results to deceive buyers. Besides, a curious or malicious exchange may pry into confidential contract terms or forge trading records, while buyers may attempt to infer underlying raw data. Existing cryptographic approaches, such as homomorphic signatures, zk-SNARKs, and commit-and-prove SNARKs, either fail to support arbitrary multi-source computations or omit the exchange from the proof pipeline, leaving buyers unable to verify that a broker legally acquired the underlying datasets with commercial derivation rights, while also risking raw data leakage. In this paper, we propose a framework, dubbed PoADL, that binds the computational integrity of derived data products to the authorized origin of their underlying datasets without exposing raw data and confidential contract terms. Then we instantiate PoADL efficiently. Specifically, in the primary layer for dataset trading, we formalize an obliviously-verifiable partially-blind three-party signature (OPTS) primitive and instantiate it without pairings under standard cryptographic assumptions by combining a perfectly hiding Pedersen commitment, a standard digital signature, and two-party ECDSA, enabling a seller, a broker, and the exchange to jointly authorize a contract while keeping private contract terms information-theoretically hidden from the exchange yet publicly verifiable on public terms and auditable upon disputes by revealing the private terms and commitment opening. In the secondary layer for product trading, we construct a multi-party homomorphic signature for NP relations (MP-HSNP) that supports arbitrary computations over inputs authenticated under distinct seller keys, achieving succinct zero-knowledge proofs and batched verification while resisting collusion and mix-and-match attacks. We formally prove the security properties, and demonstrate how PoADL extends to multi-layer data trading. Finally, we implement a prototype of PoADL and conduct a comprehensive performance evaluation, which demonstrates its efficiency and practicality.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3667) | 2026-12-30
