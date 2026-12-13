---
title: "Anamorphic Cryptographic Functionalities: One Execution, Two Functionalities"
date: "2026-12-13"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3343"
summary: "Anamorphic encryption lets a ciphertext carry a second message even when an observer knows the ordinary plaintext and decryption key. We extend this idea from hiding messages to realizing cryptographi"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Anamorphic encryption lets a ciphertext carry a second message even when an observer knows the ordinary plaintext and decryption key. We extend this idea from hiding messages to realizing cryptographic tasks. An anamorphic cryptographic functionality pairs an ordinary functionality H with a second functionality F in one execution. We specify what the observer sees, what F guarantees and which guarantees of H survive access to F. This definition unifies anamorphic encryption, signa tures and proofs of knowledge. Fixing H and varying F separates binding from transmission. In the classical random-oracle model, a strongly unforgeable signature with a long uniform public salt can bind a value for later public opening without an extra secret. If the observer sees both parties’ ordinary keys, messages and signing tapes, a silent recipient needs an extra secret or channel to receive even one bit faithfully before opening. We bound the cost of binding through collision entropy and, for key-derived randomness, the product of per-message query budgets. We construct delayed evaluation from perfectly binding commitments and give a lattice proof that certifies a second knowledge claim to a designated checker with perfect faithfulness and relaxed extraction.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3343) | 2026-12-13
