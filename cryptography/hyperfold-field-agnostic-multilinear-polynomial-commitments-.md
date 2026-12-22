---
title: "HyperFold: Field-Agnostic Multilinear Polynomial Commitments from High-Arity Foldable Codes"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3506"
summary: "We introduce HyperFold, a transparent, field-agnostic multilinear polynomial commitment scheme (PCS) with O(N log N) commitment time, O(N) opening time, and O(lambda log^2 N) proof size and verificati"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

We introduce HyperFold, a transparent, field-agnostic multilinear polynomial commitment scheme (PCS) with O(N log N) commitment time, O(N) opening time, and O(lambda log^2 N) proof size and verification time over arbitrary sufficiently large finite fields. HyperFold serves as a direct replacement for BaseFold (CRYPTO 2024), both standalone and as the inner PCS of field-agnostic code-switching schemes such as Quasar (ePrint 2026) and ERA (ASIACRYPT 2026). At the core of HyperFold are r-ary hyper-foldable codes, which generalize BaseFold's 2-to-1 foldable codes by combining r codewords per level via random diagonal scalings and a fixed hyper-invertible matrix. With fewer encoding levels and a joint primal-dual induction, their relative minimum distance approaches the Gilbert-Varshamov bound. At rate 1/2 and dimension 2^{30} over the 127-bit Mersenne prime field F_{2^{127}-1}, our 8-ary code achieves relative distance at least 0.482 with probability at least 1 - 2^{-100}, compared with 0.300 for BaseFold. Beyond distance, 8-ary encoding with addition-only hyper-invertible matrices eliminates 41.7% of the diagonal multiplications and reduces encoding time by up to 14.7% over BaseFold. From these codes, interleaving r-ary folding with sumcheck yields HyperFold, while integrating BEEP (ePrint 2026) raises the proven proximity parameter from the one-and-a-half Johnson bound to the Johnson bound. In our Rust implementation at size 2^{28}, rate 1/2, and 100-bit security over F_{2^{127}-1}, HyperFold proves in 16.8 s, verifies in 8.2 ms, and produces 1,066 KiB proofs, outperforming BaseFold by 3.6imes, 8.6imes, and 4.5imes. Enabling BEEP further reduces proof size to 602 KiB. Over the 64-bit Goldilocks field, HyperFold outperforms BaseFold by 4.3imes in proving, 12.5imes in verification, and 8.0imes in proof size, and proves 4.1imes faster than WHIR (EUROCRYPT 2025). Inside Quasar and ERA, HyperFold reduces proof sizes by up to 54%.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3506) | 2026-12-21
