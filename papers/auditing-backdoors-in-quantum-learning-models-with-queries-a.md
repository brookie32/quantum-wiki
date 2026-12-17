---
title: "Auditing Backdoors in Quantum Learning Models with Queries and State Copies"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.25424"
summary: "arXiv:2612.25424v1 Announce Type: new Abstract: Quantum learning models will for some time be trained by the few providers that own quantum hardware, and a buyer cannot see how a model was trained. We"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.25424v1 Announce Type: new Abstract: Quantum learning models will for some time be trained by the few providers that own quantum hardware, and a buyer cannot see how a model was trained. We ask when a buyer can detect a planted backdoor, either by querying the model or by measuring copies of the quantum state that the model uses. We find that the answer depends on the phases of the delivered state, which the model itself never uses. In a quantum Fourier-feature model, if the provider applies one shared pseudorandom phase function to all copies, a lattice backdoor based on continuous learning with errors is undetectable. If the specification fixes a public reference state, projecting onto it rejects backdoored copies with probability at least 1-2eta per copy up to explicit errors, where eta is the pancake width, whatever phases were delivered. Behind the first case is a general symmetry criterion: under invariant training and a shared pseudorandom group element, the auditor's view is computationally equivalent to the training transcript together with copies averaged over the group. We give two applications. For the feature map of Havlicek et al., a public fiducial state certifies any shipped state that changes the model's outputs. For a discrete-logarithm kernel with a classically hard learning task, the same cell-mass states are undetectable with randomized phases and are rejected with probability at least 1-2eta-o(1) per copy against a fixed reference. For query access, signature-based backdoors stay undetectable. For models with quantum inputs, BB84 trigger states give statistically undetectable backdoors, and an adversary holding one activated input produces two triggering inputs with probability at most 2^q(3/4)^lambda after q queries. Classical simulations confirm the predicted detection rates.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.25424) | 2026-12-17
