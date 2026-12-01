---
title: "ell_{infty} norm SVP in widetilde{O}(3^n)"
date: "2026-11-28"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3099"
summary: "We give a classical randomized algorithm for the Shortest Vector Problem in the infinity norm in widetilde{O}(3^n) time and space, improving the previous bound of 2^{2.443n+o(n)}. A variant of the alg"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

We give a classical randomized algorithm for the Shortest Vector Problem in the infinity norm in widetilde{O}(3^n) time and space, improving the previous bound of 2^{2.443n+o(n)}. A variant of the algorithm lists all shortest nonzero vectors within the same bounds. Both results, including their time and space bounds, are formally verified in Lean 4. We use the counting moment framework of Gaussian difference dynamics to construct lists with equal expected counts at each lattice point in successively smaller cubes. The key is to restrict the midpoint of each pair to a fixed inner cube, so that every allowed difference has the same region of possible midpoints. Averaging random lattice translates then preserves these expected counts through repeated differencing. We control the dependence between entries through bounds on the second counting moment, using a weighted packing estimate for cubes to bound the variation in midpoint counts. Finally, two searches based on coordinate comparisons generate the intermediate lists and recover a shortest lattice vector within the claimed time bound.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3099) | 2026-11-28
