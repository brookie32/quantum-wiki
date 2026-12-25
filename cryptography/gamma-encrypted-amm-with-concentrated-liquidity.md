---
title: "Gamma: Encrypted AMM with Concentrated Liquidity"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3567"
summary: "We present Gamma, the first privacy-preserving automated market maker (AMM) achieving a strong form of privacy called single-trade privacy---where a trader does not have to rely on other traders for p"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

We present Gamma, the first privacy-preserving automated market maker (AMM) achieving a strong form of privacy called single-trade privacy---where a trader does not have to rely on other traders for privacy---while simultaneously providing concentrated liquidity and thus capital efficiency for liquidity providers (LPs). While AMMs enable permissionless trading without an intermediary market maker, their default design does not take privacy into account, and the few protocols that offer trader privacy do so only within an anonymity set, requiring traders to pool funds with other participants or batch orders. Our protocol homomorphically evaluates the concentrated liquidity logic of Uniswap~v3/v4. Crucially, the latter's computation may involve hundreds of price ticks, and evaluating it naively increases the computational latency by orders of magnitude. We efficiently resolve this hurdle without incurring such computational blowup, by leveraging the SIMD property of CKKS. Our technical contributions include high-precision CKKS methods for comparison, inversion, lookup tables, and bootstrapping, the combination of which unlocks our use case in finance. At 64~bits of precision and with 1{,}024 price intervals to handle most real-life scenarios, Gamma successfully executes a trade in 86.4~ms on a single GPU, with an amortized latency of 54.1~ms. We further present an extension supporting 256~bits of precision, which executes a trade in 179.4~ms.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3567) | 2026-12-23
