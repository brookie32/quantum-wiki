---
title: "Waltz: Three-Round Maliciously Secure Two-Party ML-DSA with the Exact FIPS 204 Law"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3576"
summary: "Two-party ML-DSA (FIPS 204) signing for phone-server wallets and split HSMs must resist a malicious peer without a trusted helper, while keeping the standard verifier and honest signature distribution"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Two-party ML-DSA (FIPS 204) signing for phone-server wallets and split HSMs must resist a malicious peer without a trusted helper, while keeping the standard verifier and honest signature distribution. Rejection sampling makes this hard: each attempt checks norm bounds on thousands of secret coefficients without leaking rejected responses. The closest dishonest-majority design takes four online rounds, sends about 300 KB from one party per attempt, adds commitment noise, targets 40-bit statistical security, and omits conversion costs. Others need a helper or weaken security or the output law. Waltz is a three-round, helper-free, maliciously secure two-party ML-DSA protocol. First, we prove that rejected commitment openings stay statistically simulatable under any nonce-independent shift of the commitment w; paired with exact Boolean range flags, this removes arithmetic MACs on w and edaBit conversions. Second, a coded outer-product table-triple gate turns each online rejection check into a local table lookup over Galois-ring authenticated openings. Third, hashing joint-key MAC shares of all fail bits yields a symmetric release key that hides every rejected response z without garbling or a fourth round. Waltz sends 6,096 to 10,576 B per party per attempt across ML-DSA-44/65/87, 25.1× to 29.0× less total online traffic than the closest protocol, and is UC secure with 2^-64 statistical error. Honest runs match the exact hedged FIPS 204 law; a malicious peer can only abort, or bias, filter, and keep valid signatures on requested messages. In our open-source C implementation, offline traffic is 9.63 to 17.13 MB per attempt, below the closest protocol's all-in cost. Signing takes 88.1 to 101.4 ms on an emulated 50 ms WAN and 158.5 to 223.4 ms from phones to a cloud server.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3576) | 2026-12-23
