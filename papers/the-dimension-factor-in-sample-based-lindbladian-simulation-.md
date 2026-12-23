---
title: "The dimension factor in sample-based Lindbladian simulation is necessary for every protocol"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.33418"
summary: "arXiv:2612.33418v1 Announce Type: new Abstract: In sample-based Lindbladian simulation, a jump operator L on a d-dimensional system is given through copies of a program state that encodes L, and the t"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.33418v1 Announce Type: new Abstract: In sample-based Lindbladian simulation, a jump operator L on a d-dimensional system is given through copies of a program state that encodes L, and the task is to apply e^{tL_L} to error arepsilon in diamond distance. The best known protocol uses O(d t^2/arepsilon) copies, while the best known lower bound for all protocols, Omega(t^2/arepsilon), does not depend on d. We show that the factor d cannot be avoided. The bounds cover every protocol that processes a fixed number n of copies by one channel on the system and the n program registers (joint processing, ancillas, adaptivity and memory included), in the worst case over rank-one jump operators. For dge3, every such protocol needs at least (d-2)(1-e^{-t})^2/(32arepsilon) copies whenever arepsilonle(1-e^{-t})/8. For dge2 and high accuracy, every such protocol needs at least frac{d-1}{4}(1-O(t)),t^2/arepsilon copies. For wave matrix Lindbladization (WML) we prove that max{2dt,(d/2+e^{1/d})t^2/arepsilon} copies suffice, and a worst-case lower bound (frac{d-1}{4}-o(1)),t^2/arepsilon as arepsilono0. The first bound comes from a dual certificate for universal conjugation: the program of L=|0ranglelanglepsi| carries arpsi, while the target needs psi. The scalar steps of the first bound and of the upper bound are checked in Lean.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.33418) | 2026-12-22
