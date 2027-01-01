---
title: "Unifying and Improving Round-Based Geometric Differential-Linear Cryptanalysis"
date: "2026-12-31"
updated: "2027-01-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3720"
summary: "He et al. (ASIACRYPT 2026) unified standard, rotational, and internal differential-linear cryptanalysis via the difference transition function under differential independence, and noted that extending"
last_verified: "2027-01-01"
review_by: "2027-04-01"
stale: false
---

He et al. (ASIACRYPT 2026) unified standard, rotational, and internal differential-linear cryptanalysis via the difference transition function under differential independence, and noted that extending the geometric approach of Hu, Niu, and Wang (EUROCRYPT 2026) from the standard setting to the rotational and internal variants remains unexplored. We address this gap by extending the geometric approach to both variants, obtaining exact round-by-round correlation propagation using only the ordinary linear correlations of the round function. Within this framework, we show that the difference-transition-function decomposition corresponds to the zero value-mask submatrix of the correlation matrix, and that differential independence holds if and only if the zero value-mask assumption yields exact correlations. Because the full correlation vector grows exponentially with the state size, existing round-based methods approximate it by partitioning S-boxes into predefined, independent groups, which discards inter-group dependencies, while exponential per-group cost prevents simply enlarging the groups. At a fixed group size, we improve this round-based approximation for distinguisher search in two ways: searching for round-varying S-box partitions that keep coupled S-boxes together across the linear layer, and evaluating short blocks of rounds jointly without intermediate grouping via backward sparse matrix multiplication, accelerated by a one-step reduction for quadratic S-boxes. Applying these improvements extends the longest known rotational distinguisher for Ascon-p, internal distinguisher for Xoodoo-p, and standard distinguishers for GIFT-64, GIFT-128, and RECTANGLE by one round each.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3720) | 2026-12-31
