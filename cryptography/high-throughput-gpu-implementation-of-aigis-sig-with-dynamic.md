---
title: "High-Throughput GPU Implementation of Aigis-Sig with Dynamic Candidate Scheduling"
date: "2026-12-20"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3490"
summary: "Aigis-Sig is a module-lattice-based post-quantum digital signature scheme that employs asymmetric parameters to achieve compact public keys and signatures. However, signing involves extensive and repe"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Aigis-Sig is a module-lattice-based post-quantum digital signature scheme that employs asymmetric parameters to achieve compact public keys and signatures. However, signing involves extensive and repeated polynomial arithmetic, while rejection sampling introduces varying numbers of candidate trials across signing requests. These characteristics pose challenges to high-throughput implementations on graphics processing units (GPUs). In this work, we propose a GPU-oriented polynomial evaluation method and apply it to a high-throughput implementation of Aigis-Sig. We observe that fixed linear transforms and low-precision matrix products in polynomial matrix–vector multiplication admit algebraic reorganization. Based on this observation, we combine structured decomposition of the number-theoretic transform (NTT) with low-precision integer representations and exploit the bilinear relationships among component products to reduce the number of low-precision matrix multiplications from nine to six per matrix stage. Furthermore, we jointly optimize modular representations, integer reconstruction, and NTT-domain inner products to reduce the number of modular reductions in complete polynomial evaluation. To mitigate workload imbalance caused by rejection sampling, we propose dynamic candidate window scheduling, which adjusts candidate parallelism according to the number of active signing requests. We further design stage-specific GPU execution mappings according to the computational characteristics of different signing stages. Experimental results show that our implementation achieves 1.30, 0.94, and 0.86 million signatures per second for the three Aigis-Sig parameter sets, respectively, delivering a 340.4–397.7× speedup over the Aigis-Sig CPU implementation in PQMagic. Compared with representative GPU implementations of post-quantum digital signatures, our implementation achieves 1.32–1.76× and 1.13–1.52× the signing throughput of cuDilithium and ML-Cube, respectively. We further integrate our implementation into an X.509 certificate issuance application, achieving a 28.31–43.40× throughput improvement over the single-threaded CPU implementation when issuing batches of 10,000 certificates.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3490) | 2026-12-20
