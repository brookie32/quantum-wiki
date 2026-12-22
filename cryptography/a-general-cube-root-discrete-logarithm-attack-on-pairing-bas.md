---
title: "A General Cube-Root Discrete Logarithm Attack on Pairing-Based Cryptography"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3546"
summary: "We present an unconditional cube-root (widetilde{O}(r^{1/3})) algorithm for the plain discrete logarithm problem in prime-order-r finite-field subgroups, and therefore in the target group of any pairi"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

We present an unconditional cube-root (widetilde{O}(r^{1/3})) algorithm for the plain discrete logarithm problem in prime-order-r finite-field subgroups, and therefore in the target group of any pairing-based cryptosystem, whenever r - 1 admits a suitable divisor. Answering an open question of Gallant (2010) on set-orbit distinguishers, our orbit-batching method uses field addition to compress multiplicative cosets into Frobenius-invariant Gaussian periods and evaluates them in amortized widetilde{O}(1) operations per point along arithmetic progressions via a single rational generating function. Using cyclotomic norm bounds and Teichmuller lifting, the algorithm is unconditional across every characteristic and embedding degree, and extends to a preprocessing trade-off reaching widetilde{O}(r^{1/4}) online time from widetilde{O}(r^{1/2}) precomputation. Because pairing-friendly curve families parameterize r polynomially, r - 1 carries algebraic divisors automatically: this yields smoothness-free widetilde{O}(r^{1/4}) online attacks across BLS12, BN, and BLS24 (and widetilde{O}(r^{3/8}) without preprocessing), as well as widetilde{O}(r^{1/3}) attacks without preprocessing across cyclotomic families such as BW13, BW14, and BLS18 even for prime seeds, and KSS18. We compare orbit batching against Pollard's rho, NFS, and STNFS, and report a GPU demonstration solving the 118-bit Cocks--Pinch pairing challenge CP3-240. For deployed 255-bit curves such as BLS12-381, this places the unit-cost RAM complexity at widetilde{O}(r^{1/3}) approx 2^{85} operations and storage (versus sim 2^{126} for Pollard's rho and STNFS), while practical deployments remain protected by the accompanying Omega(r^{1/3}) memory barrier.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3546) | 2026-12-22
