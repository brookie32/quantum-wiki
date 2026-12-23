---
title: "Performing fault-tolerant logical measurements with little to no qubit overhead via dissection"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.37397"
summary: "arXiv:2612.37397v1 Announce Type: new Abstract: We explore an extended design space for quantum code surgery in which a target logical Pauli operator is measured by dissecting it into a product of low"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.37397v1 Announce Type: new Abstract: We explore an extended design space for quantum code surgery in which a target logical Pauli operator is measured by dissecting it into a product of low-weight section checks. We find explicit examples where the right dissection needs no auxiliary qubits whatsoever to guarantee a phenomenological fault-distance of surgery equal to that of memory. When combined with the mid-cycle or morphing method for check measurements, no additional qubits are introduced for measuring the sections either, leaving the qubit count required for logical Pauli measurements exactly equal to that required for memory. This broader design space of quantum code surgery includes minimally-invasive surgery in which no checks other than those of the memory and the sections need to be measured, naturally keeping check weight low and favoring fixed-connectivity architectures. We combine surgery with a custom morphing circuit scheduling framework to optimize logical measurement circuits for codes in the bivariate bicycle code family that we benchmark using Pauli circuit noise simulation. This scheduling framework can also be used to mitigate the effect of defective components. Finally, we explore some of the many tradeoffs that exist in general dissection-based surgery with examples, including how many auxiliary qubits to use, whether to perform invasive or minimally-invasive surgery, and time-overhead versus logical error rate.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.37397) | 2026-12-23
