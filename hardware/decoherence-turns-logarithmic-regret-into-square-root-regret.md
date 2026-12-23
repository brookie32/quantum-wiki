---
title: "Decoherence Turns Logarithmic Regret into Square-Root Regret in Online Quantum Control"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.36079"
summary: "arXiv:2612.36079v1 Announce Type: new Abstract: Online learning of quantum states charges a learner for the measurements it makes on a static state. We extend this setting to the online control of a q"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.36079v1 Announce Type: new Abstract: Online learning of quantum states charges a learner for the measurements it makes on a static state. We extend this setting to the online control of a quantum system. In every round a controller compensates an unknown Hamiltonian phase, the system decoheres at a known rate gammage0, and a projective measurement that checks the target state ends the round. The regret counts the failed checks in excess of those of an oracle controller that knows the phase. For a d-level system with a known generator and a known probe state under depolarizing noise, we show that the minimax regret over T rounds is Theta(sigma_0sqrt T+log T), where sigma_0^2 is the variance per round of the oracle's number of failed checks, and we give explicit constants for both terms. Without decoherence the regret is logarithmic, with leading constant at least frac14 in every dimension; with decoherence a qubit incurs at least sigma_0sqrt{T/2} excess failures to leading order. The lower bound holds for every adaptive policy, including policies that apply before the check any quantum instrument that maps the maximally mixed state to itself on average. Its proof bounds the Fisher information about the phase that one round can obtain by a constant multiple of the regret of that round, with a constant that is finite if and only if the system decoheres, and converts this bound into a bound on the regret with a van Trees inequality whose test function rotates with the phase. A stochastic-approximation controller that probes in pairs displaced symmetrically about its estimate attains the bound at every phase within constant factors. Simulations on Ramsey cycles confirm the bounds.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.36079) | 2026-12-23
