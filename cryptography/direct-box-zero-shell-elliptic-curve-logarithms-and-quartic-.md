---
title: "Direct-Box Zero-Shell Elliptic Curve Logarithms and Quartic-Jet Crossovers"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3711"
summary: "Analytic algorithms by Zhang and Kiltz of 2026 solve prime-field elliptic curve discrete logarithms in subexponential time without smooth orders. Grouping digits into blocks forces repeated passes, ke"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Analytic algorithms by Zhang and Kiltz of 2026 solve prime-field elliptic curve discrete logarithms in subexponential time without smooth orders. Grouping digits into blocks forces repeated passes, keeping crossovers above 6{,}400 bits on CM curves and 12{,}900 bits on general curves. We place each digit on one axis of a balanced base-B box along a nodal cubic pencil, collapsing those passes into one. Vélu's ell-isogeny discriminant ratio proves unconditionally that the general-E^4 quartic leading term never vanishes modulo p for smooth E, Q in langle P rangle setminus {O, pm P}, and distinct primes p, ell ge 5. Conformal arcsin-sn Smolyak windowing pairs with exact Sp_{2s}(Z) HKZ reduction and Riesz--Blaschke bounding. Together with ilde{O}(6^s) shifted-CVP and odd-FFT rounding, this conditionally models zero-error Las Vegas L_p[1/2, 4sqrt{2}] (CM E^2) and L_p[1/2, 8] (general E^4, without GRH). Under outward-rounded 48-bit fixed-point costing, crossovers drop to conditional 3{,}168 and 6{,}552 bits, with 256-bit costs of 2^{515.4} (2^{74.5} B RAM) and 2^{736.9} (2^{98.9} B RAM). Deployed curves stay far below every crossover, and the L_p[1/2] estimates rely on analytic homotopy, shifted-CVP runtime, and modular-descent steps whose formal proofs remain open.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3711) | 2026-12-30
