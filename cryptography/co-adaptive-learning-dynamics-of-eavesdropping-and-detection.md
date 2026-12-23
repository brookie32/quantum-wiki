---
title: "Co-Adaptive Learning Dynamics of Eavesdropping and Detection in BB84 Quantum Key Distribution"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "cryptography"
tags: [cryptography, arxiv-quant-ph]
url: "https://arxiv.org/abs/2611.16372"
summary: "arXiv:2611.16372v2 Announce Type: replace Abstract: We study the learning dynamics of a co-adaptive eavesdropper and detector in BB84 quantum key distribution, and show that the interaction does not c"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2611.16372v2 Announce Type: replace Abstract: We study the learning dynamics of a co-adaptive eavesdropper and detector in BB84 quantum key distribution, and show that the interaction does not converge. In prior work we showed that a reinforcement-learning eavesdropper can intercept BB84 while holding the quantum bit error rate below the abort threshold and keeping a usable distillable key. Here we ask whether an equally adaptive learning detector can close this stealth window. We cast the interaction as an alternating best-response game between a tabular eavesdropper and a tabular threshold-adapting detector, and we measure exploitability, the detection rate and distillable key fraction achieved by a fresh attacker best-responding to the final detector. Across three learning rules (Q-Learning, SARSA, Double Q-Learning), three channel-noise levels, and a uniform false-alarm discipline, the dynamics do not settle out to twenty rounds. The exploitability does not approach a fixed point, and its round-to-round swings do not decay. Two controls, one retraining the attacker against a frozen defender and one retraining the defender against a frozen attacker, show that the swings on each side match the variance of the best-response procedure itself. The dynamics fluctuate at the scale of best-response variance rather than converging, with neither player settling to a fixed response. The behavior is noise-dependent, and the stealth window stays open at the low noise where practical QKD operates. As a candidate cause we examine a last-mover information asymmetry, supported by significant anti persistence at intermediate noise and consistent with best-response noise at low noise. The results suggest that a learned detector cannot be certified from any single round, and that closing the window calls for breaking the information structure rather than out-adapting the attacker.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2611.16372) | 2026-12-22
