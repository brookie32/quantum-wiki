---
title: "Secret-Key CP-ABE for Unbounded Circuits from Plain LWE"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3530"
summary: "From decisional LWE without circular security, we construct secret-key ciphertext-policy attribute-based encryption for circuits of unbounded depth, width and input length. We achieve selective securi"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

From decisional LWE without circular security, we construct secret-key ciphertext-policy attribute-based encryption for circuits of unbounded depth, width and input length. We achieve selective security with adaptive key and encryption queries while keeping the secret part of each attribute key polynomial in the security parameter alone. Using a fresh output mask and a local correction at each gate, we obtain our main technical ingredient, the first shift-hiding pseudorandom function (PRF) for unbounded circuits from plain LWE. This PRF also gives function-hiding reusable garbling for unbounded circuits with a private input encoder whose running time is independent of the size and depth of the circuit. We assume quasipolynomial hardness of LWE with superpolynomial modulus-to-noise ratios.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3530) | 2026-12-22
