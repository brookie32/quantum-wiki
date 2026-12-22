---
title: "Inert Index-NFS: Single-Field Discrete Logarithms and a Kilobit Trapdoor in F_{p^2}"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3521"
summary: "Two-field Number Field Sieve (NFS) algorithms for discrete logarithms in large-characteristic F_{p^{2eta}} (Q = p^{2eta}, frac{2}{3} < alpha_p le 1) remain at L_Q[1/3, (64/9)^{1/3} approx 1.9230] (GJL"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Two-field Number Field Sieve (NFS) algorithms for discrete logarithms in large-characteristic F_{p^{2eta}} (Q = p^{2eta}, frac{2}{3} < alpha_p le 1) remain at L_Q[1/3, (64/9)^{1/3} approx 1.9230] (GJL) or 1.9019 (MNFS). Building on the one-sided factoring sieve (https://eprint.iacr.org/2026/3085), Inert Index-NFS removes the second number field by forcing p into the local equation-order index of a single field K = Q[x]/(f). For Q = p^2, every polynomial in the determinant-p^3 lattice Lambda_m(p) enforces (x - m)^2 mid f pmod{p}. Under local admissibility, omega = (alpha - m)G(alpha)/p generates an index-p local maximal order above a unique inert degree-2 prime mathfrak{p}, while coprime linear pairs a - balpha vanish under the ell^e-Sylow map for odd ell^e parallel (p + 1). We establish determinant minimality, local p-maximality, conductor-kernel identification, GRH surjectivity, and exact target lifting. Conditionally on explicit selection and generation heuristics, general-prime DLP in F_{p^{2eta}}^imes reaches L_Q[1/3, (48/9)^{1/3} approx 1.7472], while index-form trapdoors reach L_Q[1/3, (16/9)^{1/3} approx 1.2114] on G_{ell^e} subset mu_{p+1} (equal to L_p[1/3, 1.5263] in base p, strictly below two-field STNFS at L_Q[1/3, 1.5263]). We validate general primes up to 136-bit F_{p^2}^imes with Lean 4.28.0 mechanization and test known-field LLL trapdoor recovery. Finally, we complete a 1024-bit F_{p^2}^imes trapdoor discrete logarithm (495-bit subgroup); sieving and clean linear algebra take 423.26 node-hours (6.18 physical core-years, 53.4 active wall hours) on MeluXina, vs. roughly 400 core-years for Fried et al.'s prime-field hidden SNFS record despite a 3.1imes greater subgroup bit length.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3521) | 2026-12-22
