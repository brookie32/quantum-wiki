---
title: "Contextuality Degrees of the Four-Qubit Pauli Space and Its Quadrics"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2610.26465"
summary: "arXiv:2610.26465v2 Announce Type: replace Abstract: The contextuality degree of a set of Pauli contexts is the least number of contexts that every noncontextual pm1 assignment violates. For the four-q"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2610.26465v2 Announce Type: replace Abstract: The contextuality degree of a set of Pauli contexts is the least number of contexts that every noncontextual pm1 assignment violates. For the four-qubit hyperbolic quadric Q^{+}(7,2), with 135 points and 1575 lines as contexts, Muller et al. conjectured that the degree is 315 and that the violated contexts of every optimal assignment form a dual polar space DW(5,2). We prove both conjectures. The lower bound has a short proof by hand: every doily of the quadric contains ten Peres-Mermin grids that cover each of its lines four times, so every assignment violates at least three of its fifteen lines, and averaging over the doilies gives 1575/5=315. An assignment is optimal exactly when, in every doily, the lines it violates are the three lines of one ruling of one grid. With this as a SAT encoding, we show that there are exactly 240 optimal violated sets, one orbit of O^+(8,2), each isomorphic to DW(5,2). The same argument gives the lower bound lceil L/5rceil for every quadric with L lines in Nge3 qubits. For the elliptic quadric Q^{-}(7,2) this bound is not tight: a computer-assisted search with an integer certificate shows that its degree is 315, a fraction 5/17 of its lines. Averaging over elliptic sections then gives deg,W(7,2)=1575, deg,Q^{+}(9,2)=6975, and the bound lceil5L/17rceil for all larger quadrics and symplectic spaces. The values 315, 1575 and 6975 were obtained independently, and shortly before us, by Jonah, with a different computer-assisted proof; we re-implement his proof with a separately written checker and reproduce his census orbit by orbit. The theorem for Q^{+}(7,2) is kernel-checked in Lean 4, and the classification of the optima is certified by a DRAT proof checked by the verified checker cake_lpr.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2610.26465) | 2026-12-14
