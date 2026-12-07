---
title: "Embedding LLM Agents in Computational Chemistry Algorithms--The Case of Agent-ADAPT-VQE"
date: "2026-12-07"
updated: "2026-12-07"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.07285"
summary: "arXiv:2612.07285v1 Announce Type: new Abstract: Large language model (LLM) agents can develop computational chemistry algorithms by revising candidate programs in light of their performance. Here we i"
last_verified: "2026-12-07"
review_by: "2027-03-07"
stale: false
---

arXiv:2612.07285v1 Announce Type: new Abstract: Large language model (LLM) agents can develop computational chemistry algorithms by revising candidate programs in light of their performance. Here we investigate an agent-in-the-loop design in which the algorithm calls an LLM agent during execution and uses its response to determine the next numerical operation. We apply this design to the adaptive variational quantum eigensolver ADAPT-VQE, where selecting excitations and optimizing their amplitudes require repeated measurements as the circuit grows. In Agent-ADAPT-VQE, the agent uses the current circuit, accumulated measurements, recent operations, and their cost to decide whether to screen excitations, grow the circuit, relax amplitudes, or test convergence. In noiseless simulations at 27 geometries of methane, phosphine, and hypochlorous acid, Agent-ADAPTVQE required 88.5-99.5% fewer equivalent energy evaluations than full-pool single-operator ADAPT-VQE at a common gradient threshold. At each geometry, parameter counts agreed within 6%, and energy errors relative to full configuration interaction differed by at most 0.166 mHa. These findings suggest that embedding LLM agents as a computational resource during execution offers a broader way to improve computational chemistry algorithms.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.07285) | 2026-12-07
