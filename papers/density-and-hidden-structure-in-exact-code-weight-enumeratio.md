---
title: "Density and Hidden Structure in Exact Code Weight Enumeration"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3303"
summary: "We study the problem of computing the complete integer weight distribution of an arbitrary coset of a length-(n) binary linear code in deterministic polynomial bit space. Lu, Zhang, Wang, and Ren prev"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

We study the problem of computing the complete integer weight distribution of an arbitrary coset of a length-(n) binary linear code in deterministic polynomial bit space. Lu, Zhang, Wang, and Ren previously obtained worst-case running-time exponents (0.390) at half rate and (39/89 approx 0.4382) across all rates. By combining three new ingredients---a five-bit carry compression for imaginary-point Taylor expansions, fractional weighted information sets from matroid partitioning, and batched Fourier--Hermite summation---we unconditionally improve these exponents to (0.356535) at half rate and (0.362642) across all rates. We then investigate how matrix density and hidden algebraic structure govern the barrier to subexponential time. First, we give an unconditional reduction from exact coset enumeration to bipartite Boolean tensor networks with (O(nlog d)) wires, where (d=2+s/n) and (s) is the number of nonzeros in the input generator or parity-check matrix. Conditional on OpenAI's Boolean tensor contraction bound (Theorem~D.1), this yields time (2^{O(nlog d/sqrt{log n})}operatorname{poly}(|I|)) whenever (log d le sqrt{log n}). Second, we show that matrix sparsity is not necessary for sparse tensor descriptions: we construct a recognizable family of half-rate codes in which every generator and parity-check matrix has (Omega(n^2)) nonzeros, yet bounded-weight codewords allow us to recover a linear-size auxiliary parity system in polynomial time after any unknown coordinate permutation, yielding conditional time (2^{O(n/sqrt{log n})}). Third, we extend sparse reductions via two-sided tree differences with minimum-cut exception trimming, while proving that random systematic matrices resist this preprocessing. Finally, we examine structural reductions and representation barriers. We reduce general half-rate coset enumeration to (O(n)) queries to a single ordinary weight layer (A_{4lfloor M/24rfloor}(D)) of doubly even self-dual (Type~II) codes of length at most (4.2n+O(1)). In contrast, we prove that with high probability a random half-rate code (and its middle weight layer) admits no coordinatewise projection encoding as a union of at most (2^{n/16}) projected 3-CNFs on (O(n^{8/7}/(log n)^{1/7})) variables, showing that subexponential reductions must either alter the witness space or use signed cancellations.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3303) | 2026-12-11
