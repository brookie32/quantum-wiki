---
title: "Quantum FinOps: A Working Definition and Capability Map from Quantum Execution Cost"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "tools"
tags: [tools, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.25351"
summary: "arXiv:2612.25351v1 Announce Type: new Abstract: Quantum computing resources are widely accessed through cloud services with usage-based pricing models. Although the term Quantum FinOps has emerged in "
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

arXiv:2612.25351v1 Announce Type: new Abstract: Quantum computing resources are widely accessed through cloud services with usage-based pricing models. Although the term Quantum FinOps has emerged in industry literature, it lacks a formal academic definition, and the existing FinOps Framework does not explicitly address quantum computing. We propose a working definition of Quantum FinOps and examine the applicability of conventional cloud FinOps assumptions using billing records and measurement outcomes from 250 jobs executed on IBM's Fez, IQM's Garnet and Rigetti's Cepheus-1-108Q. All three billing models exhibited discrete increments with respect to execution time or shot count. On IBM's Fez, reported usage was consistent with circuit execution time combined with a fixed per-job overhead and rounded to whole seconds, with execution accounting for only 1.3-19% of billed usage. Across the three services, the cost per shot for a 100-shot job was 13-20 times that of a 2,000-shot job. IBM's heuristic estimate differed by less than 3% from the aggregate list-price valuation of USD 360, yet after rounding, accurately estimated the billed usage of only 25 of the 100 jobs. Under a simulated spending limit of USD 100, only the job-level billing model remained within the limit while utilizing more than 90% of the budget. For circuits with known outputs, 1-9 shots were sufficient to obtain a correct computational result with a probability of at least 0.99 at the minimum charge per job. However, 48 of the 50 jobs on Rigetti's Cepheus-1-108Q returned measurement outcomes inconsistent with their intended circuits despite being quoted the expected charge. Based on these findings, we map 14 FinOps capabilities to quantum computing services, propose a provider-neutral billing record, examine its applicability using an Amazon Braket billing export, and identify open research problems.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.25351) | 2026-12-17
