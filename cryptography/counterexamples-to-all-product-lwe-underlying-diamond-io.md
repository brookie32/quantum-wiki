---
title: "Counterexamples to All-Product LWE Underlying Diamond iO"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3682"
summary: "Diamond iO (Suegami et al., ePrint 2025/236) is a recent lattice-based indistinguishability obfuscation (iO) scheme that replaces recursive encryption in the transformation from functional encryption "
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Diamond iO (Suegami et al., ePrint 2025/236) is a recent lattice-based indistinguishability obfuscation (iO) scheme that replaces recursive encryption in the transformation from functional encryption (FE) to iO with products of matrices selected by the input bits, which makes the transformation asymptotically and concretely cheaper than the underlying FE scheme. Its security relies on all-product LWE, a new assumption introduced for this construction, which posits that LWE samples whose secrets are products of secret matrices selected by the input bits are jointly pseudorandom over all inputs. We present two counterexamples to all-product LWE, each of which applies when the lattice dimension n is below a threshold determined by the security parameter lambda, the modulus q, and the input length L of the obfuscated circuit. The first is a zeroizing attack adapted from an attack on adaptive LWE (Abram et al., STOC 2025). The second applies attacks on LWE with a uniform ternary secret that run in time superpolynomial in lambda to a sample contained in all-product LWE. For the parameters in the concrete estimates of Diamond iO, avoiding these counterexamples requires a lattice dimension eight times larger than the one used there. The first counterexample further extends to an attack on the search variant of all-product LWE that recovers a secret vector, which would also recover a circuit obfuscated by Diamond iO; however, this attack does not apply to parameters ensuring the correctness of Diamond iO. Avoiding these attacks requires the lattice dimension or the modulus to grow with L, which makes the evaluation cost superlinear in L. These results therefore indicate that the matrix-product approach to the FE-to-iO transformation, not only Diamond iO itself, does not scale to long inputs without sacrificing either security or efficiency. GPT-6 Astra and Claude Opus 5.5 assisted in developing and refining these results. See the end of the introduction for details.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3682) | 2026-12-30
