---
title: "Learned measurement-conditioned priors for matrix-product-state tomography"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2607.11273"
summary: "arXiv:2607.11273v2 Announce Type: replace Abstract: We revisit learned matrix-product-state (MPS) tomography from nine local Pauli settings under a strict evaluation: prior-only and shuffled-record co"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2607.11273v2 Announce Type: replace Abstract: We revisit learned matrix-product-state (MPS) tomography from nine local Pauli settings under a strict evaluation: prior-only and shuffled-record controls, and classical fits tuned on held-out data, from least squares (LS) to multinomial likelihoods. A network mapping the record to MPS cores performs genuine tomography but is not reliably more accurate than tuned LS. Used instead as a prior, through a penalty of one minus the fidelity to its estimate in a likelihood fit started there, it improves on tuned LS in every configuration we test on two state families (6 to 10 qubits, 20 to 200 shots per setting) and, on the circuit family, on the best classical fit by 0.016 to 0.088, more at fewer shots. Smaller gains persist at 16 to 32 qubits (0.007 to 0.015) and larger ones at bond dimension 4 (up to 0.097), where the network alone is inaccurate. With bitstring records the stronger multinomial likelihood still gains 0.004 to 0.006 from the prior. Penalties toward the family's mean or nearest training state recover little of this gain, which comes from the network's conditioning on the data. A chi-squared gate falls back to the classical fit when the prior misfits the record; up to 10 qubits the gated estimator is never worse than LS by more than 0.006 over 78 conditions, but the gate loses power at 24 and 32 qubits and cannot detect states the protocol does not distinguish. On 150 states prepared on IBM Heron hardware at 6 to 32 qubits, a simulation-trained network improves fidelity to the intended state over both classical fits by 0.026 to 0.069 at equal shot count; at 16 and 32 qubits a fivefold larger budget helps the classical fit more. For observables outside the protocol the refined estimate gives the lowest error and narrowest intervals.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2607.11273) | 2026-12-22
