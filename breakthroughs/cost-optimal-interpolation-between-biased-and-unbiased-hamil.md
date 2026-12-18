---
title: "Cost-Optimal Interpolation Between Biased and Unbiased Hamiltonian Simulation"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "breakthroughs"
tags: [breakthroughs, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17988"
summary: "arXiv:2612.17988v1 Announce Type: new Abstract: Randomized product-formula algorithms offer advantages over their deterministic counterparts and are expected to play a key role in achieving the first "
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.17988v1 Announce Type: new Abstract: Randomized product-formula algorithms offer advantages over their deterministic counterparts and are expected to play a key role in achieving the first practical quantum advantage in the early fault-tolerant era. Among them, qDRIFT trades bias against gate count, whereas Time Evolution by Probabilistic Angle Interpolation (TE-PAI) is unbiased but trades gate count against sampling overhead. In this work, we propose Generalized TE-PAI, a framework that unifies these ideas and allows the trade-off among bias, gate count, and sampling overhead to be tuned to a prescribed accuracy. Generalized TE-PAI continuously interpolates between TE-PAI and its biased variant (Biased TE-PAI), which is the counterpart of qDRIFT within the framework. Like TE-PAI, Generalized TE-PAI retains a finite expected gate count in the limit of infinitely many Trotter steps; in this limit, its error bound depends on the interpolation parameters only through a weighted ell_1-norm of the Hamiltonian coefficients, which replaces the ell_1-norm governing qDRIFT and TE-PAI. Under suitable approximations, we analytically minimize the total cost under a prescribed error budget. We find that for small error budgets, an intermediate interpolation between TE-PAI and Biased TE-PAI achieves a lower cost than either method alone. Numerical simulations further demonstrate cost advantages at the same actual MSE across multiple Hamiltonian instances, input states, and observables. Our framework provides a systematic way to allocate a prescribed error budget between bias and statistical fluctuations, offering flexibility in meeting problem-specific accuracy requirements.



## Related
- [[rate-optimal-quantum-discrete-simulation-optimization|Rate-Optimal Quantum Discrete Simulation Optimization]]
- [[bounded-error-quantum-simulation-via-hamiltonian-and-lindbla|Bounded-Error Quantum Simulation via Hamiltonian and Lindbladian Learning]]

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17988) | 2026-12-14
