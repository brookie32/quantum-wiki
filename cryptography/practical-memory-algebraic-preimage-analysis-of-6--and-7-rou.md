---
title: "Practical-Memory Algebraic Preimage Analysis of 6- and 7-Round SHA3-384 and 6-Round SHA3-512"
date: "2026-12-31"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3714"
summary: "Existing preimage constructions on round-reduced NIST FIPS 202 SHA3-384 and SHA3-512 either reach at most 4 rounds with modest memory or extend to 6--9 rounds via high-degree polynomial evaluation at "
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Existing preimage constructions on round-reduced NIST FIPS 202 SHA3-384 and SHA3-512 either reach at most 4 rounds with modest memory or extend to 6--9 rounds via high-degree polynomial evaluation at the expense of uninstantiable memory (2^{104.2} to 2^{320} bits). In this paper, we present practical-memory algebraic preimage evaluations for 6- and 7-round SHA3-384 and 6-round SHA3-512. Combining a two-block 56-dimensional two-round linear subspace for SHA3-384 (C_0 = 128 capacity bit conditions) and a single-block 128-dimensional one-round linear subspace for SHA3-512 with hi_{R-1}^{-1} inversion across the first output row (320 bits) reduces the target filter equations to algebraic degree D = 8 (6-round SHA3-384) and D = 16 (7-round SHA3-384 and 6-round SHA3-512). Using a horizontal single-register Fast M"obius evaluator with sequential early exit, we obtain time complexity 2^{375.08} in 2^{34.35} bits (2.56ext{ GiB}) of memory for 6-round SHA3-384, and under a 256ext{ GiB} memory budget (2^{40.98} bits = 252.1ext{ GiB}) we obtain 2^{380.57} for 7-round SHA3-384 and 2^{508.55} for 6-round SHA3-512.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3714) | 2026-12-31
