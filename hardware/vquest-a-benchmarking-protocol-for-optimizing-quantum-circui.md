---
title: "VQuEST: A Benchmarking Protocol for Optimizing Quantum Circuit Compilation"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.06541"
summary: "arXiv:2612.06541v1 Announce Type: new Abstract: Evaluating quantum circuit optimizers on noisy hardware is confounded by calibration drift, differences in qubit placement, and gates added by routing. "
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.06541v1 Announce Type: new Abstract: Evaluating quantum circuit optimizers on noisy hardware is confounded by calibration drift, differences in qubit placement, and gates added by routing. Here, we introduce VQuEST, a five-step, same-job hardware benchmarking protocol that verifies every output circuit, quantifies gate counts with open-source tools, executes the jobs on hardware, separates the measured gain by stage, and tests how well a per-gate error model fitted to the baseline predicts the result. We apply the protocol to QuantufAi's QoreIQ optimizer on five circuits of 4 to 10 qubits across four IBM Heron processors. QoreIQ achieved higher success rates than Qiskit's highest transpiler optimization level (Level 3) in all 25 comparisons, by 38.8 percentage points on average, of which 26.2 came from the rewrite and 12.6 from post-compilation gate reduction. A per-gate error model fitted only to Qiskit's circuits (effective error 0.29-0.56% per two-qubit gate) predicted QoreIQ's success with a median observed-to-predicted ratio of 0.97. Because the protocol requires only an optimizer's output, it is reusable across optimizers and hardware providers. To demonstrate this, we also evaluate it on Rigetti Cepheus-1-108Q and IQM Emerald hardware, observing gains of 36.8 and 48.4 percentage points, respectively.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.06541) | 2026-12-07
