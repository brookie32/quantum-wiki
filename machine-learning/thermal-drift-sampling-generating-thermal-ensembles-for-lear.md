---
title: "Thermal-Drift Sampling: Generating Thermal Ensembles for Learning Many-Body Systems"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "machine-learning"
tags: [machine-learning, arxiv-quant-ph]
url: "https://arxiv.org/abs/2602.05912"
summary: "arXiv:2602.05912v3 Announce Type: replace Abstract: Thermal equilibrium states of many-body Hamiltonians are central to studying quantum chaos, phases of matter, and quantum machine learning. Yet exis"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2602.05912v3 Announce Type: replace Abstract: Thermal equilibrium states of many-body Hamiltonians are central to studying quantum chaos, phases of matter, and quantum machine learning. Yet existing quantum thermal-state algorithms target one specified Hamiltonian at a time, requiring separate circuit preparation for each instance when assembling large labeled ensembles. Here, we introduce the quantum thermal-drift channel, a new primitive that enables a measurement-controlled sampling algorithm to autonomously generate thermal states together with their Hamiltonian labels for general physical models. We prove that the algorithm is efficient: its total gate count scales polynomially with system size, inverse temperature, and inverse precision, establishing a polynomial resource bound for random thermal-state generation. In numerical benchmarks on many-body spin models, neural networks trained on the sampled state-label pairs accurately predict local thermal observables and discriminate thermal states across unseen Hamiltonians while substantially accelerating single-instance inference. These results establish a scalable, quantum-native route to generating labeled thermal-state data for supervised learning of quantum many-body systems.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2602.05912) | 2026-12-07
