---
title: "Learning to Prepare Many-Body States from Randomized Measurements"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.32750"
summary: "arXiv:2612.32750v1 Announce Type: new Abstract: We show how a single equilibrium measurement record can supply the initial state for a family of quantum quenches. Our hybrid quantum--classical learnin"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.32750v1 Announce Type: new Abstract: We show how a single equilibrium measurement record can supply the initial state for a family of quantum quenches. Our hybrid quantum--classical learning algorithm maps randomized measurements to reusable preparation circuits. Once trained on related ground states, it sets all gate angles from a new record in one pass without knowing the source couplings. We derive sharp bounds on the optimal mean infidelity in terms of which states the encoder distinguishes and which the circuit can prepare. With 8192 simulated shots per state, models selected by validation loss reach mean test fidelities of 0.963 and 0.992 on 16-spin cluster-Ising and XXZ chains, respectively. The encoders group cluster-Ising states by phase and XXZ states by half-chain entanglement without labels for either property. After a quench, local measurements on the evolved state probe many-spin correlations in the initial state. In both ten-spin chains, this reduces the root-mean-square error in the response by over 70% relative to classical shadows for the same number of copies per time point. Circuits inferred from three spatial averages per run of a 16-qubit Fermi-Hubbard experiment predict the pattern of antiferromagnetic correlations in held-out data. We reuse each circuit to simulate spin and charge transport at different interaction strengths. These results open the way to exploring nonequilibrium dynamics on one quantum platform using equilibrium data from another.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.32750) | 2026-12-22
