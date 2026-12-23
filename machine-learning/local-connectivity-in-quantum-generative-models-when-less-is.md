---
title: "Local Connectivity in Quantum Generative Models: When Less Is Enough"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35363"
summary: "arXiv:2612.35363v1 Announce Type: new Abstract: In classical restricted Boltzmann machines (RBMs) with n visible and m hidden units, coupling each hidden unit to k visible units merely cuts per-step e"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35363v1 Announce Type: new Abstract: In classical restricted Boltzmann machines (RBMs) with n visible and m hidden units, coupling each hidden unit to k visible units merely cuts per-step evaluation cost from O(nm) to O(km) operations, so all-to-all connectivity is the default. Reducing k in quantum Boltzmann machines (QBMs) also cuts operations; however, extra couplings here require noisy physical gates rather than the reliable arithmetic operations of classical RBMs, adding overhead and error. Finding the fewest couplings therefore pays off more in QBMs, which we formalise as the minimum sufficient connectivity k^*(q,epsilon): the smallest k at which a given model learns a target distribution q within tolerance epsilon. Using semi-quantum RBMs (sqRBMs) as a testbed, we find k^*<n on standard benchmarks for every target except parity, which provably requires full connectivity. To probe target dependence, we introduce a physically grounded continuously tunable family of targets for generative models built from monitored quantum circuits that exhibit measurement-induced phase transitions. A single parameter, the measurement rate p, controls entanglement and continuously tunes the learning difficulty of the output bitstring distributions. As the rate increases, k^* falls steadily from near n to 1 for all visible system sizes studied (nle 12). At matched numbers of visible and hidden units, sqRBMs require no more connectivity on average than classical RBMs and reach target accuracy on the hardest targets, where classical models mostly fail. For Gibbs-state preparation circuits compiled to an IBM heavy-hex device, lowering k sharply cuts the routing-dominated two-qubit gate count. Connectivity in QBMs is thus not a fixed default but a target-dependent design choice. We release the generator and training code so others can test their own models on this benchmark.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35363) | 2026-12-22
