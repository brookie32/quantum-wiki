---
title: "Certifying Block-Encoding Optimality and Success Probability for Finite-Difference Stencils"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2607.11596"
summary: "arXiv:2607.11596v2 Announce Type: replace Abstract: Quantum algorithms for partial differential equations access the discretized differential operator through a block encoding, and two of its properti"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2607.11596v2 Announce Type: replace Abstract: Quantum algorithms for partial differential equations access the discretized differential operator through a block encoding, and two of its properties, the subnormalization and the post-selection success probability, determine the cost of downstream solvers. Whether the natural encoding attains the best possible subnormalization, and how its success probability behaves as the grid is refined, have so far been settled only for individual operators. We develop a framework that certifies both properties for periodic finite-difference operators directly from the stencil coefficients, much as classical numerical analysis reads accuracy and stability from them. Whether the natural encoding attains the optimal subnormalization is read off the coefficients, and their moments govern the success probability. The moment order fixes how fast it decays as the grid is refined, a decay that no exact block encoding can avoid, and sets the success-probability guarantees for inputs known only through part of their spectrum. The framework recovers the optimal block encoding of the Laplacian and shows that raising the order of accuracy adds no normalization overhead for second derivatives but does for first derivatives. For advection-diffusion, the encoding is optimal exactly when the mesh Peclet number is at most two, the same threshold below which classical central differencing is free of spurious oscillations.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2607.11596) | 2026-12-22
