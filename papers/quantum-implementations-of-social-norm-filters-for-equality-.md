---
title: "Quantum Implementations of Social-Norm Filters for Equality in Multiagent Bargaining"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.21002"
summary: "arXiv:2612.21002v2 Announce Type: cross Abstract: Classical bargaining predicts that self-interested agents exploit proposal power, whereas human bargaining is often less unequal. We ask whether a pro"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.21002v2 Announce Type: cross Abstract: Classical bargaining predicts that self-interested agents exploit proposal power, whereas human bargaining is often less unequal. We ask whether a protocol can impose norm-like pressure toward equality without changing agents' utilities, internal architectures, or classical bargaining actions. We introduce an implementation filter: after a protocol selects or accepts an allocation a, a fixed, nonstrategic unit implements it with public probability p_nu(a); otherwise, the original continuation or failure rule applies. This poses two challenges. First, p_nu(a) must reshape equilibrium incentives. We construct calibrated filters for dictator allocation, Rubinstein alternating-offers bargaining, and N-player unanimity bargaining. Within the stated proposal domains and equilibrium classes, nu=0 reproduces the corresponding classical equilibrium allocation, increasing nu monotonically reduces dictator or proposer advantage, and nu=1 yields equal division. Second, agents must know p_nu(a) but not the realized filter outcome when acting; the implementation should also support distributed execution and statistical auditing. We design entanglement-based realizations of the three filters. Under the stated assumptions, entanglement makes outcomes unpredictable when agents act and enables partial physical audits through Bell and multipartite-state tests. Component-level IBM experiments for the alternating-offers and unanimity filters broadly preserve the predicted ordering of pass probabilities. They validate implementation components, not complete bargaining games or strategic behavior. The framework provides a mechanism-design primitive for norm-aligned multiagent systems and human--agent negotiation.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.21002) | 2026-12-17
