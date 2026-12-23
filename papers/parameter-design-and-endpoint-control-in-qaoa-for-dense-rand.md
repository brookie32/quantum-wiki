---
title: "Parameter Design and Endpoint Control in QAOA for Dense Random Satisfiable 3-SAT"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2605.20288"
summary: "arXiv:2605.20288v2 Announce Type: replace Abstract: We design angles for the quantum approximate optimization algorithm (QAOA) so that the one-shot failure probability decays as a prescribed inverse p"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2605.20288v2 Announce Type: replace Abstract: We design angles for the quantum approximate optimization algorithm (QAOA) so that the one-shot failure probability decays as a prescribed inverse power of the number of variables. Each formula is drawn by sampling lceil n^{3/2}rceil independent uniform 3-clauses on n variables and conditioning on satisfiability. Given any fixed integer qge1, our construction uses smooth adiabatic-manifold parameterization (SAMP) to generate all 2p angles from n,p,q alone, without instance-specific training. The total absolute angle is fixed at pi n^{3/2} per generator. With high probability over the formula, the failure probability is Theta_q(n^{-q}) simultaneously for all depths lceil n^{9/10}rceille ple n. Constant-amplitude linear ramps at the same depths and budgets have a failure probability bounded away from zero even with signs optimized per formula. At constant radius, our polynomial polar angle of degree 2q-1 makes the cost turn on and the mixer turn off to order q+1. For a class of smooth schedules, we derive the leading failure amplitude in the original gate order. The excitation at cost turn-on propagates and interferes with the response at mixer turn-off. Both amplitudes in our design scale as n^{-q/2} because each endpoint has order q+1. Despite mirror-symmetric controls, the uniformly stronger entrance response prevents complete cancellation, giving a failure probability of order n^{-q}. For power-law profiles, quadratic cost turn-on with cubic mixer turn-off gives about 410 times the asymptotic failure coefficient of the reverse assignment. Yet cubic mixer turn-off gave higher one-shot success on all 64 planted formulas tested at n=p=16, each with multiple solutions.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2605.20288) | 2026-12-23
