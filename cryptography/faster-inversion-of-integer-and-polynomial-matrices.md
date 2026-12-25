---
title: "Faster Inversion of Integer and Polynomial Matrices"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3560"
summary: "We deterministically compute the inverse and signed determinant of a nonsingular integer matrix A of order n in widetilde{O}(n^3log(nlVert A rVert_{max})) bit operations, where lVert A rVert_{max} is "
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

We deterministically compute the inverse and signed determinant of a nonsingular integer matrix A of order n in widetilde{O}(n^3log(nlVert A rVert_{max})) bit operations, where lVert A rVert_{max} is the largest absolute entry. For each fixed arepsilon>0, this saves a factor of n^{1/8+arepsilon} up to polylogarithmic factors over the previous deterministic bound with exponent 3.125+arepsilon. The algorithm recovers the fractional parts of A^{-1} by removing large cyclic subgroups, then determines the integer parts by selecting columns at increasing precision. A Las Vegas algorithm attains the same bound in expectation by removing a random border in stages. Both bounds are independent of the condition number. For a nonsingular polynomial matrix over Z[x] of degree d and maximum absolute coefficient H, one integer inversion yields all coefficients of the adjugate and determinant in widetilde{O}(n^3(1+D)log(n(d+1)H)) bit operations. Here Dle nd is the maximum sum of entry degrees along a permutation, with zero entries assigned weight zero. For nge3, the integer and polynomial bounds match the worst-case output sizes up to polylogarithmic factors, even on unimodular inputs. For A,BinZ^{nimes n} with A nonsingular, we use modular lifting to solve either AX=B or XA=B in mbox{widetilde{O}(n^3log(nlVert A rVert_{max})+n^{2.134}log(1+lVert A rVert_{max}))} bit operations.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3560) | 2026-12-23
