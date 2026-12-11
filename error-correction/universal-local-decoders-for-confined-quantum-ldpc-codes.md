---
title: "Universal local decoders for confined quantum LDPC codes"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17305"
summary: "arXiv:2612.17305v1 Announce Type: new Abstract: The landscape of qLDPC decoding suffers from a gap between the empirical success of code-generic algorithms and the largely code-specific nature of exis"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.17305v1 Announce Type: new Abstract: The landscape of qLDPC decoding suffers from a gap between the empirical success of code-generic algorithms and the largely code-specific nature of existing theoretical guarantees. To address this, we develop a universal local inference decoder, inspired by the statistical mechanics of cooling, whose computational efficiency follows directly from the energy landscape of the code. The universality is as follows: given any CSS qLDPC code family with linear confinement, local inference provides a non-zero threshold against local stochastic errors with average decoding time E[t_{dec}] = O(n). In addition, the algorithm is ``single-shot,'' and is robust to measurement errors. By introducing the concept of bounded local descent, we establish a hierarchy on energy landscapes of qLDPC codes governing decoding complexity, obtaining worst-case O(n) decoding with both adversarial and threshold guarantees. The local inference framework unifies the decoding of several families of good qLDPC codes. Beyond asymptotic guarantees, we demonstrate the flexibility of local inference via an efficient numerical implementation, achieving improved thresholds over small-set-flip on quantum expander codes. See github.com/siddhant-midha/universal-local-inference for finite-size numerical experiments on various code families, including Bivariate Bicycle and Mitten codes.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17305) | 2026-12-11
