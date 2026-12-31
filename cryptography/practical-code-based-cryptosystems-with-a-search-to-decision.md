---
title: "Practical code-based cryptosystems with a search-to-decision reduction"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3698"
summary: "Search-to-decision reductions guarantee that the decisional problems underlying IND-CPA security are as hard as the search problems targeted by attacks. Alekhnovich's cryptosystem, whose security reli"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Search-to-decision reductions guarantee that the decisional problems underlying IND-CPA security are as hard as the search problems targeted by attacks. Alekhnovich's cryptosystem, whose security relies solely on decoding random linear codes, enjoys such a reduction, but its known variants require more than 15MB for public key plus ciphertext. Structured schemes such as HQC are compact but lose this reduction with their current parameters. We show that both settings can benefit from it at a reasonable cost. First, we introduce Square-Noise, an Alekhnovich-like scheme with a search-to-decision reduction and a provable decryption failure rate, obtained through a concatenated Reed-Muller/Reed-Solomon code whose structure is instrumental in the analysis. At NIST level 1, its public key plus ciphertext is 578kB, about twice that of Classic McEliece. Second, building on recent work of Bombar, Couvreur and Debris-Alazard, we propose HQC parameters with a search-to-decision reduction, at a cost of only a few percent at NIST level 5.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3698) | 2026-12-30
