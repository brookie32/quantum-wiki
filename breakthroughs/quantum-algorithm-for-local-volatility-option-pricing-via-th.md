---
title: "Quantum Algorithm for Local-Volatility Option Pricing via the Kolmogorov Equation"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "breakthroughs"
tags: [breakthroughs, arxiv-quant-ph]
url: "https://arxiv.org/abs/2511.04942"
summary: "arXiv:2511.04942v2 Announce Type: replace Abstract: The solution of option-pricing problems may turn out to be computationally demanding due to non-linear and path-dependent payoffs, the high dimensio"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2511.04942v2 Announce Type: replace Abstract: The solution of option-pricing problems may turn out to be computationally demanding due to non-linear and path-dependent payoffs, the high dimensionality arising from multiple underlying assets, and sophisticated models of price dynamics. In this context, quantum computing has been proposed as a means to address these challenges efficiently. Prevailing approaches either simulate the stochastic differential equations governing the forward dynamics of underlying asset prices or directly solve the backward pricing partial differential equation. Here, we present an end-to-end quantum algorithmic framework that solves the Kolmogorov forward (Fokker-Planck) partial differential equation for local-volatility models by mapping it to a Hamiltonian-simulation problem via the Schrodingerisation technique. The algorithm specifies how to prepare the initial quantum state, perform Hamiltonian simulation, and efficiently recover the option price via a swap test. Thus, our end-to-end framework offers a potential route toward quantum advantage for challenging option-pricing tasks. In particular we obtain a polynomial advantage in grid size for the discretization of a single dimension compared with backward Euler time stepping. Nevertheless, the true power of our methodology lies in pricing high-dimensional systems, such as baskets of options, because its Hamiltonian-simulation stage scales polynomially with dimension and does not exhibit the curse of dimensionality associated with full tensor-product finite-difference grids.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2511.04942) | 2026-12-23
