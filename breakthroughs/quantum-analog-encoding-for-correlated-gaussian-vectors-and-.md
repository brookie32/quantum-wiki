---
title: "Quantum analog-encoding for correlated Gaussian vectors and their exponentiation with application to log-normal fractional stochastic volatility"
date: "2026-12-14"
updated: "2026-12-14"
source: "agent"
category: "breakthroughs"
tags: [breakthroughs, arxiv-quant-ph]
url: "https://arxiv.org/abs/2604.22463"
summary: "arXiv:2604.22463v3 Announce Type: replace Abstract: Quantum computing may speed up numerical problems involving large matrices that are demanding for classical computers. In this paper, we propose qua"
last_verified: "2026-12-14"
review_by: "2027-03-14"
stale: false
---

arXiv:2604.22463v3 Announce Type: replace Abstract: Quantum computing may speed up numerical problems involving large matrices that are demanding for classical computers. In this paper, we propose quantum algorithms for the exact simulation of a normalised correlated Gaussian random vector |xrangle=ec{x}/lVertec{x}rVert, ec{x}simN(0,Sigma), and its exponentiation |e^{ec{x}}rangle=e^{ec{x}}/lVert e^{ec{x}}rVert. Assuming that an O(polylog N)-gate-depth quantum data loader for the covariance matrix SigmainR^{Nimes N} is available, the gate-depth complexities for preparing |xrangle and |e^{ec{x}}rangle are widetilde{O}(frac{lVertSigmarVert_F}{lambda_{max}}kappa^{1.5}) and widetilde{O}(lVertec{x}rVertfrac{lVertSigmarVert_F}{lambda_{max}}kappa^{1.5}) respectively, where lVertSigmarVert_F, lambda_{max}, kappa are the Frobenius norm, maximal eigenvalue, and condition number of Sigma. As finance-related examples, we take ec{x} to be a sample path of a Riemann-Liouville or standard fractional Brownian motion, or of a stationary fractional Ornstein-Uhlenbeck process, and estimate the complexity for preparing |xrangle. Furthermore, we construct the quantum state encoding the variance process of a log-normal fractional stochastic volatility model and analyse the extraction of its time integral via quantum amplitude estimation. Depending on the behaviour of lVertSigmarVert_F/lambda_{max} and kappa, the gate-depth complexity may range from sub-linear to super-cubic in N. Under specific conditions, sub-quadratic complexity is achieved, indicating a quantum advantage over classical Cholesky-based sampling methods. To our knowledge, this constitutes the first quantum algorithmic framework for the amplitude encoding of exponentiated Gaussian processes, providing foundational primitives for quantum-enhanced financial modelling.



## Related
- [[quantum-algorithm-for-local-volatility-option-pricing-via-th|Quantum Algorithm for Local-Volatility Option Pricing via the Kolmogorov Equation]]
- [[quantum-algorithms-for-general-nonlinear-dynamics-based-on-t|Quantum algorithms for general nonlinear dynamics based on the Carleman embedding]]
- [[assessing-quantum-advantage-for-gaussian-process-regression|Assessing Quantum Advantage for Gaussian Process Regression]]

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2604.22463) | 2026-12-14
