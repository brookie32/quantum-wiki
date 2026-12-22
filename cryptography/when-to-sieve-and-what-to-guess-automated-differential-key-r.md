---
title: "When to Sieve and What to Guess: Automated Differential Key Recovery on SPN Ciphers"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3535"
summary: "In a differential attack, the cost of key recovery depends on the order in which key bits are guessed and candidate pairs are filtered. We automate the choice of this order for bit-oriented substituti"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

In a differential attack, the cost of key recovery depends on the order in which key bits are guessed and candidate pairs are filtered. We automate the choice of this order for bit-oriented substitution–permutation networks using a mixed-integer nonlinear program (MINLP). The model tracks round-key bits across rounds, so a bit shared by several S-boxes need only be guessed once. It also deduces key bits from XOR and S-box relations in the key schedule. Linear relations between key bits encode weak-key conditions directly. For 21-round GIFT-64, the model reduces the estimated key-recovery cost from 2^{121.66} to 2^{117.67} equivalent encryptions. For 27-round GIFT-128, it reduces the corresponding cost from 2^{118.78} to 2^{114.09}. It also yields less costly schedules for previously studied weak-key classes of both ciphers. For 19-round PRESENT-128, we obtain a new differential attack whose key-recovery phase costs an estimated 2^{111.94} equivalent encryptions. Compared with the tool of Boura et al. (EUROCRYPT 2024), our model reduces the estimated key-recovery cost by factors of 2^{7.97} for 18-round RECTANGLE-80 and 2^{20.04} for 19-round RECTANGLE-128.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3535) | 2026-12-22
