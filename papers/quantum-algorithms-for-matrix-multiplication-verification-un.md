---
title: "Quantum Algorithms for Matrix Multiplication Verification under Sparsity Assumptions"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16272"
summary: "arXiv:2612.16272v1 Announce Type: new Abstract: We study quantum algorithms for matrix multiplication verification in two input models. In the first model, A,B,C are nimes n integer matrices with bina"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16272v1 Announce Type: new Abstract: We study quantum algorithms for matrix multiplication verification in two input models. In the first model, A,B,C are nimes n integer matrices with binary-string entries, and each query reads one bit of an entry. We verify AB=C when every row of A or every column of B has at most a constant number of nonzero entries. The nonzero positions are not supplied. Let d be the maximum magnitude bit length in A,B, with log n=O(d). For ABne C, our quantum walk algorithm has expected running time and bit query complexity widetilde O(nsqrt d+nd/sqrt{h(W)}), where |W| counts incorrect entries of C and h(W)=min{|W|,n}. Worst-case bounds are widetilde O(nd). The algorithm has one-sided error. Every reported mismatch identifies an erroneous bit and the correct product entry. For 1le t_Cle n^2d erroneous output bits, a sparse family requires Omega(nsqrt{d/lceil t_C/(nd)rceil}) bit queries. For every dle wle n, the worst expected cost at |W|=w is widetildeTheta(nsqrt d). In the second model, we verify the unitary matrix product U_1(t)U_2(t)=U(t) for all tge0 using forward time evolution queries. The unknown traceless Hamiltonians H_1,H_2,H each have at most M nonzero coefficients in the Pauli basis, all bounded in absolute value by a known Lambda. When H_1 and H_2 commute, verification reduces to checking H_1+H_2=H. We assume either this equality holds or the maximum coefficient magnitude of H_1+H_2-H is at least Delta>0. Learning the coefficients takes expected total evolution time widetilde O(M/Delta). After storage preparation, Grover search verifies the coefficient relation in widetilde O(sqrt M) time.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16272) | 2026-12-11
