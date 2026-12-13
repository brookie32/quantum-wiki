---
title: "Quadratic Statistical Randomized Encoding for All Functions"
date: "2026-12-13"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3345"
summary: "In their seminal FOCS'00 paper, Ishai and Kushilevitz showed that every function admits a degree-3 randomized encoding with perfect correctness and privacy, whereas degree 2 is not universal with perf"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

In their seminal FOCS'00 paper, Ishai and Kushilevitz showed that every function admits a degree-3 randomized encoding with perfect correctness and privacy, whereas degree 2 is not universal with perfect privacy. They asked whether degree 2 becomes universal when negligible statistical errors are allowed. The question subsequently resurfaced in numerous contexts and became a central open problem in information-theoretic cryptography. It remained open even for computationally private encodings. We resolve this long-standing question in the affirmative: every finite function admits a degree-2, 3-local randomized encoding with correctness and privacy errors at most (2^{-lambda}). Moreover, the encoding is efficient for functions in (NC^1) and several log-space classes. Assuming one-way functions in (NC^1), every polynomial-time computable function also admits an efficient degree-2, 3-local encoding with computational privacy. Combined with existing results and new reductions, our theorem resolves several longstanding questions in low-complexity cryptography, complexity theory, and secure computation. In particular, we obtain: (1) Cryptography with optimal locality 3 under standard assumptions, a cryptographic analogue of the worst-case hardness of 3-SAT, improving the 4-local constructions of Applebaum, Ishai, and Kushilevitz (FOCS'04). (2) Completeness results for Range Avoidance and Entropy Difference on quadratic 3-local circuits, strengthening the results of Ren, Santhanam, and Wang (FOCS'22) and Dvir, Gutfreund, Rothblum, and Vadhan (ICS'11). (3) The first non-interactive, statistically private client-server MPC protocol tolerating corruption of a minority of the servers and an arbitrary subset of the clients, resolving a problem posed by Barkol, Ishai, and Weinreb (JoC'10). (4) New MPC completeness results, including the completeness of certain two-party functionalities with public output under non-interactive reductions, even against active adversaries with selective abort, resolving questions raised in previous works (ITCS'20, CRYPTO'22, TCC'24). Our construction starts with a simple quadratic encoding with constant privacy error and amplifies its privacy through iterated Reed–Muller secret sharing. The analysis exploits the specific structure of the initial leakage, combining a finite coding-theoretic calculation with a general cubic amplification bound. The construction, together with the initial reduction of its full analysis to the finite coding problem, was developed by human researchers. The solution to this finite problem was subsequently discovered through discussions with ChatGPT Pro (Astra).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3345) | 2026-12-13
