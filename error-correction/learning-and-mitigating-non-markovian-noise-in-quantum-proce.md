---
title: "Learning and mitigating non-Markovian noise in quantum processors"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.25327"
summary: "arXiv:2612.25327v1 Announce Type: new Abstract: Noise in current quantum processors often exhibits temporal correlations, posing challenges for benchmarking, error correction, and error mitigation pro"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.25327v1 Announce Type: new Abstract: Noise in current quantum processors often exhibits temporal correlations, posing challenges for benchmarking, error correction, and error mitigation protocols that typically rely on Markovian noise models. Here, we introduce a framework for characterizing and mitigating non-Markovian noise based on a generalized Pauli-Lindblad model that incorporates quasistatic fluctuators associated with individual qubits and their couplings. These fluctuators capture noise sources, such as two-level systems or leakage, whose states remain fixed during a circuit execution but vary from shot to shot. We show that the model can be learned from the decay of Pauli expectation values under repeated gate layers through a scalable fitting procedure. Experiments on the exttt{ibm_aachen} processor demonstrate that our model predicts expectation values of observables in noisy quantum circuits more accurately than conventional Markovian models. To further demonstrate the utility of the model, we develop a probabilistic error cancellation protocol based on Neumann series inversion of individual noise sources, achieving improved mitigation accuracy over conventional approaches with only modest additional sampling overhead. Our results establish a practical framework for incorporating temporal noise correlations into the modeling and management of errors in quantum processors.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.25327) | 2026-12-17
