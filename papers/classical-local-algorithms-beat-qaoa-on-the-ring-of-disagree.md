---
title: "Classical Local Algorithms Beat QAOA on the Ring of Disagrees"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.06404"
summary: "arXiv:2612.06404v1 Announce Type: new Abstract: The ring of disagrees, or MaxCut on a cycle, is a minimal setting for studying optimisation with limited local information. The optimal expected cut fra"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.06404v1 Announce Type: new Abstract: The ring of disagrees, or MaxCut on a cycle, is a minimal setting for studying optimisation with limited local information. The optimal expected cut fraction of the quantum approximate optimisation algorithm (QAOA) at level p was recently shown to be (2p+1)/(2p+2) on cycles of length nge2p+2. Can a classical local algorithm, in which every vertex applies the same rule to independent random seeds within radius p, exceed this value? For independent uniform seeds in [-1,1], we prove that the answer is no if the rule is spin-flip odd, meaning that its output reverses almost surely when all input seeds are negated. The optimum among such rules is exactly the QAOA value, attained both by a cosine-weighted linear rule and by a nonlinear rule using the seed of largest magnitude. Relaxing oddness permits better cuts at every radius. At radius one, a four-symbol rule achieves 97/128>3/4. For every pge2, a translation-equivariant, reflection-invariant rule based on the positions of the three largest seeds cuts a larger expected fraction of edges than QAOA, by Theta(p^{-2}) as p grows. Consulting further ranks of the window raises the expected cut fraction for pge3, and a correction based on the signs of the seeds adds a further 1/(4^p((p+1)!)^2) for every pge2. These rules are explicit and require no parameter optimisation. Moreover, a finite-label version of the top-three rule beats QAOA using O(log p) independent fair bits per vertex. A universal upper bound of (2p+2)/(2p+3) places the top-three rule within O(p^{-4}) of the optimum over all measurable local rules in this model. Consequently, this optimum exceeds the level-p QAOA value by 1/(4p^2)-5/(8p^3)+O(p^{-4}) as poinfty.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.06404) | 2026-12-07
