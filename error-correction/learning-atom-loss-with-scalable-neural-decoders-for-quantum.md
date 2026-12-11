---
title: "Learning Atom Loss with Scalable Neural Decoders for Quantum Error Correction"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17014"
summary: "arXiv:2612.17014v1 Announce Type: new Abstract: Neutral-atom quantum processors provide a scalable platform for fault-tolerant quantum computing, with atom loss representing a primary physical error m"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.17014v1 Announce Type: new Abstract: Neutral-atom quantum processors provide a scalable platform for fault-tolerant quantum computing, with atom loss representing a primary physical error mechanism. Lost atoms complicate syndrome decoding and must be actively replaced before vacancies accumulate. We address both challenges on surface codes with a single causal, multi-scale convolutional architecture, ASCEND. Progressively grown from distance 3 to 19 with favorable depth scaling, ASCEND reduces the logical error rate at distance 19 to 0.15 times that of envelope matching and 0.44 times that of its correlated variant under circuit-level noise. With final-readout loss flags, its effective loss distance scales nearly as d. Using only feed-forward convolutions without recurrent state, ASCEND decodes continuously in a streaming mode by evaluating each round once and maintains a stable logical error per round over 1,025 rounds at distance 9. We further explore using ASCEND for closed-loop atom replacement by adding an output head that estimates per-site loss probabilities. At d=7 under a projected rubidium noise model with a one-round feedback delay, this approach nearly halves the logical error per round compared with the best periodic schedule, while requiring only about one-sixth as many replacements. A single neural architecture therefore has the potential to unify scalable decoding and closed-loop control for neutral-atom qubits.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17014) | 2026-12-11
