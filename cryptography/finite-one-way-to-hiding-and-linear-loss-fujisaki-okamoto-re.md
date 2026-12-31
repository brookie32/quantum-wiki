---
title: "Finite One-Way to Hiding and Linear-Loss Fujisaki-Okamoto Reductions without QRAM"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3663"
summary: "Post-quantum security proofs in the quantum random-oracle model, especially for the Fujisaki-Okamoto (FO) transform underlying modern KEMs, rely on one-way to hiding (O2H) lemmas, whose classic single"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Post-quantum security proofs in the quantum random-oracle model, especially for the Fujisaki-Okamoto (FO) transform underlying modern KEMs, rely on one-way to hiding (O2H) lemmas, whose classic single-sided square-root loss halves the security exponent. Prior linear-loss bounds either give up single-sided access, quantum inputs, or linear query depth, or use unbounded quantum walks with stopping-time error tails and either quantum random-access memory (QRAM) or simulation overhead beyond any polylog factor. We overcome all of these barriers at once with a fixed-length signed quantum walk over the palindrome of forward execution, acceptance reflection, and inverse execution. Unmarked paths cancel identically in finite time with zero tail, while palindrome symmetry gives both a linear gap bound Deltale 2P (for flag probability P) and a matching operator-square bound, using single-sided reversible access, one possibly entangled quantum input, and linear oracle depth. To remove QRAM, we introduce a moving-cut scheduler whose barriers outrun causal chains, cutting static exclusive-memory simulation to polylog ordinary-gate overhead. The operator-square bound enables non-commuting signed amplification and, with address-preserving membership XORs and dyadic Fourier-parity recording, extracts a witness with probability at least Delta/4 at O(sqrt{log D}) overhead in query depth D. For FO encapsulation, these techniques yield finite, QRAM-free linear-loss reductions with a public-key encryption bias factor of two. They cover both passive security (even under randomized decryption) and single-challenge KEM IND-CCA with deterministic decryption and coherent fixed-function implicit rejection.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3663) | 2026-12-30
