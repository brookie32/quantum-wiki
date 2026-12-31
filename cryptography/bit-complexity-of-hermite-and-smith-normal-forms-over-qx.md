---
title: "Bit Complexity of Hermite and Smith Normal Forms over Q[x]"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3688"
summary: "This work establishes the worst-case optimal bit complexity of computing the Hermite normal form over Q[x], up to polylogarithmic factors. Let AinZ[x]^{nimes n} be nonsingular of degree at most dge1. "
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

This work establishes the worst-case optimal bit complexity of computing the Hermite normal form over Q[x], up to polylogarithmic factors. Let AinZ[x]^{nimes n} be nonsingular of degree at most dge1. Write D=eget A and L=2+log d+log|A|, where |A| is the largest absolute coefficient. We write coefficients explicitly in binary. Our deterministic and Las Vegas algorithms compute the column Hermite form H in widetilde{O}(n^3dL(n+D)) bit operations on every execution. In the worst case, computing H costs widetilde{O}(n^4d^2L). Returning the unimodular multiplier U in AU=H raises the optimal worst-case bound to widetilde{O}(n^5d^2L). The diagonal degrees of H give a sharper bound for the pair. Even with input coefficients in {-1,0,1}, one family requires Omega(n^4d^2) bits for H and Omega(n^5d^2) bits for U. For the Smith diagonal, integer specialization and Wronskian projections give a deterministic bound of widetilde{O}(n^{201/52+arepsilon}d^2L) for any fixed arepsilon>0. A Las Vegas algorithm uses widetilde{O}(n^4dL+n^2dsqrt{dL}) bit operations in expectation, or widetilde{O}(n^{13/4+arepsilon}L) for bounded d. We also compute a factored Hermite form in expected widetilde{O}(n^3dL(n+D)) bit operations. Even the best choice of reduced generators requires this many bits in the worst case, up to polylogarithmic factors.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3688) | 2026-12-30
