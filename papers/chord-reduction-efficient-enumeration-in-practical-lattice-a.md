---
title: "Chord Reduction: Efficient Enumeration in Practical Lattice Attacks"
date: "2026-11-27"
updated: "2026-11-29"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3087"
summary: "Most of the lattice attacks consider their targets in the infinity norm. The short solutions of the short integer solution problem behind lattice signatures, the errors of learning with errors with bo"
last_verified: "2026-11-29"
review_by: "2027-02-27"
stale: false
---

Most of the lattice attacks consider their targets in the infinity norm. The short solutions of the short integer solution problem behind lattice signatures, the errors of learning with errors with bounded noise, and the candidates of relation collection all live in an axis parallel box, which is the unit ball of a weighted infinity norm. The enumeration engines in use are built for the Euclidean ball, so a box of half side eta in dimension d is attacked through the ball of radius etasqrt{d} that bounds it, at a cost never quantified. Exhaustive procedures adapted to a box exist only in dimension two, and above it the known ones either pay one initialisation per line or per plane, independently of the output size, or lose part of the solution set. A separate gap concerns the enumeration tree, because Gama et al. (EUROCRYPT 2010) asked for a way to discard the nodes that lead to no solution and mentioned that they had been unable to obtain one. In this work, we fill these gaps. We settle the structure of box enumeration in every dimension, we prove precise first moment identities that turn the cost model of a box into a theorem, and we build chord reduction and the chord sieve, which enumerate a box natively. We show that the bound ball costs a factor at least (pi e/2)^{d/2}/(6sqrt{d}) in visited points, and we resolve the inactive node problem by showing that deciding liveness of a node is NP-hard while all inactive nodes lie in an explicit thin shell that one gauge evaluation detects. Our implementation shows every point of a box with 1.03 to 2.31 nodes per point and is up to 29 times faster than the procedures in use.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3087) | 2026-11-27
