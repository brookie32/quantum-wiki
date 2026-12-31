---
title: "Faster Exact QR Decomposition and Gram–Schmidt Orthogonalization over the Integers: Applications to size reduction and loose reduction"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3683"
summary: "For an mimes n integer matrix with independent columns and b-bit entries, we compute fraction-free QR, normalized thin QR, and rational Gram--Schmidt orthogonalization (GSO) together in widetilde{O}(m"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

For an mimes n integer matrix with independent columns and b-bit entries, we compute fraction-free QR, normalized thin QR, and rational Gram--Schmidt orthogonalization (GSO) together in widetilde{O}(mn^2b) deterministic bit operations. We encode each normalized entry by its sign and reduced square. For fixed column order and separately encoded entries, this bound is worst-case optimal up to polylogarithmic factors for each factorization. For unknown rank rge 1, we compute the compact factors in the original column order in widetilde{O}_{arepsilon}((mnr^{heta-2}+(m+n)r^2)b) bit operations, where heta=9/4+arepsilon for fixed 0<arepsilon<3/4. For full column rank, block projections take widetilde{O}_{arepsilon}(mn^{heta-1}b) bit operations when every leading Gram determinant has O(b+log m) bits. We encode projected inner products by pairings on finite abelian groups. Reversing projections gives size reduction, and sharing them gives loose reduction. For square inputs, both take widetilde{O}(n^3b) bit operations, with b bounding the entry bit lengths of both inputs in loose reduction. The respective transformation and rounding matrices can each require Omega(n^3b) bits. For the reduced basis alone, both algorithms take widetilde{O}_{arepsilon}(n^heta(h+lambda)) bit operations, where h=b+lceillog_2(2n)rceil and lambda measures the average bit length of intermediate denominators. Neither algorithm needs lambda in advance. A uniform subcubic bound remains open.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3683) | 2026-12-30
