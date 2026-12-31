---
title: "Atomic Payments for zkSNARKs as a Service"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3674"
summary: "Given their widespread applications, recent years have witnessed significant advances in the design, efficiency, and deployment of zkSNARKs. Despite this progress, proof generation in zkSNARKs remains"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Given their widespread applications, recent years have witnessed significant advances in the design, efficiency, and deployment of zkSNARKs. Despite this progress, proof generation in zkSNARKs remains orders of magnitude more expensive than verification and can be prohibitively costly on commodity hardware for many practically relevant relations. A recent line of work on zkSNARKs as a Service (zkSaaS) [USENIX Security '22, '23, '25] addresses this bottleneck by allowing computationally constrained clients to privately outsource proof generation to a collection of powerful external servers, even when some of them may be untrusted. This paradigm is already being commercialized, with proof-delegation networks operating in production. Existing zkSaaS protocols, however, provide no mechanism for atomically exchanging the generated proof for payment. The main challenge is one of fair exchange: if the client pays first, malicious servers may abort after receiving payment; if the servers release the proof first, a malicious client may obtain and use it without paying. In this work, we introduce a framework for zkSaaS with atomic payments between a client and n servers. Our framework provides fairness for the client, ensuring that an honest client pays only if it obtains a valid proof, and fairness for server, ensuring that honest servers are compensated for their work, while preserving the privacy guarantees of the underlying zkSaaS protocol. Since fair exchange is impossible in general without external arbitration, we employ a blockchain as a decentralized arbiter. Importantly, our framework requires only standard signature-authorized payments, as supported by blockchains such as Bitcoin, and does not rely on expressive smart contracts. We present a novel and efficient realization of our framework for the Groth16-based zkSaaS protocol of Ozdemir and Boneh [USENIX Security '22], together with a proof-of-concept implementation demonstrating its practical efficiency.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3674) | 2026-12-30
