---
title: "Sugar QUASI: (t + g)-of-n Hash-Based Multisignatures"
date: "2026-12-24"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3605"
summary: "We introduce Sugar QUASI, a hash-based (t+g)-of-n multisignature scheme in which each party authenticates a short independently salted digest of the message. Although an individual share may verify ag"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

We introduce Sugar QUASI, a hash-based (t+g)-of-n multisignature scheme in which each party authenticates a short independently salted digest of the message. Although an individual share may verify against several messages, the probability that a valid multisignature misrepresents g or more honest voters is negligible. Consequently, in the presence of at most t corrupt voters, any t+g contributions suffice to establish that at least one honest party signed the certified message. Unlike previous QUASI constructions, Sugar QUASI requires neither pre-validation of the message nor quorum intersection to provide this guarantee. We establish security in the classical random oracle under adaptive signing requests, and additionally establish agreement for sufficiently intersecting quorums. For 100 voters, with at most 30 corrupt, setting g = 10 yields 51-byte signature shares and a multisignature of 3,583 bytes for 70 signers.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3605) | 2026-12-24
