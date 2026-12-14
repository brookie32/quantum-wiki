---
title: "Logical Encoding, Error Mitigation, and Optimization in Variational Eigensolvers: A Two-Qubit H_2 Case Study of the NISQ-to-Early-Fault-Tolerant Transition"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.17841"
summary: "arXiv:2612.17841v1 Announce Type: new Abstract: Moving variational quantum algorithms from noisy intermediate-scale quantum (NISQ) hardware to early fault-tolerant devices changes both how a circuit e"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2612.17841v1 Announce Type: new Abstract: Moving variational quantum algorithms from noisy intermediate-scale quantum (NISQ) hardware to early fault-tolerant devices changes both how a circuit executes and how its parameters are optimized. We separate these two effects for the variational quantum eigensolver (VQE) on H_2 in a minimal basis, an exact two-qubit problem, protected by the [[5, 1, 3]] code using paired training and frozen-parameter evaluation. Under ideal syndrome extraction and single-fault recovery, protected Clifford errors in the energy and exact gradient fall from first to second order in the physical Clifford noise strength lambda_C, while pre-encoding noise on injected rotation states stays first order. In an exact logical-level simulation of the 19-qubit encoded protocol, encoding lowers the final energy error up to lambda_C = 0.15, cutting it by 195 mHa at lambda_C = 0.05 (176 mHa from execution bias and 19 mHa from a better learned state that proves sensitive to optimizer tuning), before reversing near the decoder fixed point lambda_C simeq 0.19. At a fixed qubit-shot budget, a second concatenation level helps only above a break-even shot count, located within a factor of two to four by a two-parameter semi-empirical rule. With hardware-rate molecular noise, full protection under ideal recovery leaves a second-order bias (0.24 mHa at 20imes nominal rates) roughly four times below the 800-sample standard error of probabilistic error cancellation (PEC) despite a squared one-norm overhead of 1.002, showing that estimator variance, not one-norm overhead, decides whether mitigation after correction is worthwhile. Conversely, pre-encoding rotation noise or first-order recovery faults restore a first-order residual where PEC pays off at 103-104 accepted samples.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.17841) | 2026-12-14
