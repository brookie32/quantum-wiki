---
title: "Breaking the Fukuoka MQ Challenge Type III (n=39, m=78) Record on Commodity GPUs"
date: "2026-11-29"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3111"
summary: "The Fukuoka MQ Challenge tests how fast real machines can solve random quadratic equations over finite fields—the hardness assumption behind multivariate post-quantum signatures. Its Type III track (F"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

The Fukuoka MQ Challenge tests how fast real machines can solve random quadratic equations over finite fields—the hardness assumption behind multivariate post-quantum signatures. Its Type III track (F_{31}, m=2n) had stood at n=38, m=76 for six years, since August 2020. Guessing one variable drops the linearization degree from eight to seven, turning 78 quadratics into a 45.4-million-variable linear system that cannot fit explicitly in GPU memory. We solve it with an implicit INT8 Tensor Core Krylov sampler (BW1), a host-memory-tiled GPU polynomial-matrix solver (BW2), and fast root extraction (BW3). Evaluating eight of 31 guesses in approximately 96 hours recovered a verified 78/78 root at x_{38}=18. Our six-GPU study finds that commodity high-SM-count L40S cards beat flagship H100/B200 accelerators on BW1 cost per guess, putting an expected 16-guess search around $740 of L40S cloud GPU compute, excluding host charges. RTX PRO 6000 delivers the fastest measured full runs. The solution awaits official leaderboard confirmation; released sources and an independent verifier make the result directly checkable.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3111) | 2026-11-29
