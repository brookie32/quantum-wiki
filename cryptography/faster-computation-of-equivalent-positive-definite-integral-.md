---
title: "Faster Computation of Equivalent Positive Definite Integral Quadratic Forms"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3680"
summary: "Let P be a nonzero positive semidefinite integral matrix of order n and rank d. We compute a positive definite integral matrix Q and an explicit unimodular matrix U such that [ UPU^{extrm{T}}=extrm{di"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Let P be a nonzero positive semidefinite integral matrix of order n and rank d. We compute a positive definite integral matrix Q and an explicit unimodular matrix U such that [ UPU^{extrm{T}}=extrm{diag}(0_{n-d},Q),quad lVert QrVert_{max}le d lVert PrVert_{max},quad lVert UrVert_{max}lefrac{lVert PrVert_{max}^{d/2}}{sqrt{et Q}} . ] Here lVert PrVert_{max} denotes the largest absolute entry of P. With ell=lceillog_2(2+nlVert PrVert_{max})rceil, we give two deterministic algorithms that compute both matrices in widetilde O(n^2dell) bit operations, hence widetilde O(n^3ell) in the worst case. Neither requires Hermite normal form. extbf{The improved cubic bound is worst-case optimal up to polylogarithmic factors for the explicit outputs of both algorithms.} On one family of inputs, U alone occupies Omega(n^3ell) bits. On another, every algorithm that lifts a prescribed quotient basis must write this many bits, even when the basis entries lie in {0,frac12,1}. The first algorithm chooses the basis and its lifts in one elimination pass. The second computes integer relations independently of the basis. Both recover U by inverting integer matrices with small entries. When n-d=1, both minimize lVert UrVert_{max} over all unimodular splittings.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3680) | 2026-12-30
