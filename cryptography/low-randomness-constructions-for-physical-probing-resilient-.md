---
title: "Low-Randomness Constructions for Physical Probing Resilient Shamir Secret Sharing"
date: "2026-11-28"
updated: "2026-11-30"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3091"
summary: "When Shamir's (k,n) secret sharing runs in hardware over an extension field F_{p^d} (such as F_{2^{128}}), physical probing can leak coordinates (or bits when p = 2) from every share simultaneously, m"
last_verified: "2026-11-30"
review_by: "2027-02-28"
stale: false
---

When Shamir's (k,n) secret sharing runs in hardware over an extension field F_{p^d} (such as F_{2^{128}}), physical probing can leak coordinates (or bits when p = 2) from every share simultaneously, making security depend critically on the public evaluation points. Prior schemes achieve security using n independent random evaluation points (Maji et al., EUROCRYPT 2024; Nguyen, EUROCRYPT 2025), while Venkitesh (ITC 2026) reduced setup randomness to one random field element via a Möbius orbit. However, single-seed union bounds hit a tight ceiling at cryptographic failure probabilities and existing single-seed bounds do not simultaneously cover full share corruptions alongside physical probing. We present simpler low-randomness setups for unmodified Shamir secret sharing in every prime characteristic p ge 2, ensuring perfect security (statistical distance =0) whenever the one-time setup succeeds. For k ge 3, a two-seed rational-pole setup generalizes Venkitesh's orbit and doubles its union-bound limits, raising single-coordinate security (elta le 2^{-64}) from 8-9 to 26 parties (F_{2^{128}}) and 23 to 55 (F_{2^{256}}). One additive shift simultaneously resists all le k - 2 corruptions plus probing. We also provide Lean~4 core proofs for the same.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3091) | 2026-11-28
