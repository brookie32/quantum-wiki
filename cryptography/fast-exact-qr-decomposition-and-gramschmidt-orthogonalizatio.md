---
title: "Fast Exact QR Decomposition and Gram–Schmidt Orthogonalization over the Integers"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3631"
summary: "We give a deterministic algorithm for exact QR decomposition and Gram--Schmidt orthogonalization of an mimes n integer matrix of full column rank with b-bit entries. It computes the fraction-free QR f"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

We give a deterministic algorithm for exact QR decomposition and Gram--Schmidt orthogonalization of an mimes n integer matrix of full column rank with b-bit entries. It computes the fraction-free QR factors, the rational orthogonal vectors, their squared norms and all projection coefficients in widetilde(mn^2b) bit operations. For square matrices the cost is widetilde(n^3b). We construct inputs for which the primitive integer directions and the reduced rational vectors each require Omega(mn^2(b+log m)) bits. The algorithm thus matches the worst-case size of either explicit output up to polylogarithmic factors. The algorithm recovers one column of the projected matrix at a time from a pairing on a finite abelian group. Each projection makes a row and a column of the pairing matrix vanish. We use these two relations to control the size of the group throughout the computation. For a matrix of arbitrary rank r, a divide-and-conquer algorithm computes the compact factors in widetilde(mn(1+r)b) bit operations and preserves the original column order.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3631) | 2026-12-25
