---
title: "Towards Asymptotically Optimal Pseudorandom Functions: Linear-Size Circuits with Exponentially Small Bias"
date: "2026-11-28"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3105"
summary: "extit{Pseudorandom functions} (PRFs) are a central object in cryptography and computational complexity theory. Can we simultaneously maximize their asymptotic security and efficiency, realizing expone"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

extit{Pseudorandom functions} (PRFs) are a central object in cryptography and computational complexity theory. Can we simultaneously maximize their asymptotic security and efficiency, realizing exponentially secure PRFs by linear-size circuits? The recent claimed refutation of the Exponential Time Hypothesis suggests otherwise. However, it does not seem to rule out an exponentially secure PRF realized by extit{key-dependent} linear-size circuits. We make progress towards this goal by constructing a family of keyed functions F_K:{0,1}^no{0,1}^n, where |K|=O(n), with the following guarantees: • extbf{Linear-size circuits.} There is a polynomial-time algorithm mapping Kin{0,1}^{O(n)} to an O(n)-size Boolean circuit for F_K with bounded fan-in, or alternatively a MOD_2ircMOD_3ircMOD_2 circuit with O(n) gates. • extbf{Exponentially small bias.} Each nonempty parity of the truth-table distribution over {0,1}^{ndot 2^n}, induced by a uniform choice of K, has bias at most 2^{-2n}. This implies that F_K^1, returning the first output bit of F_K, is 2^{-n}-close to n-wise independent. Prior to our work, a family of O(n)-size circuits which is 2^{-n}-close to t-wise independent was only known for t=O(1). Our construction follows the alternating-moduli paradigm put forward in [BIPSW18], and our analysis proves the first strong pseudorandomness guarantees for PRF candidates of this kind. The above small-bias property establishes provable exponential security against “linear attacks,” which cover many practical cryptanalysis techniques. We complement this by providing heuristic evidence for exponential security against other known cryptanalysis techniques. Optimized variants of the construction serve as a promising basis for practical symmetric cryptography with strong provable guarantees. Finally, beyond direct applications to cryptography and hardness of learning, our conjectures imply natural proof barriers for linear-size circuits and for depth-3 ACC^0 circuits.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3105) | 2026-11-28
