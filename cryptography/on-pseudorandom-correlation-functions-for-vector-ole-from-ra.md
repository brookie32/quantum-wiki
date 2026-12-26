---
title: "On Pseudorandom Correlation Functions for Vector-OLE from Random Oracles"
date: "2026-12-23"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3597"
summary: "We study the existence of pseudorandom correlation functions for the vector oblivious linear evaluation correlation (VOLE-PCF) in the random oracle model. Following the work of (Boyle et al., FOCS 202"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

We study the existence of pseudorandom correlation functions for the vector oblivious linear evaluation correlation (VOLE-PCF) in the random oracle model. Following the work of (Boyle et al., FOCS 2020), VOLE-PCFs have been constructed under a variety of code-based assumptions, number-theoretic assumptions, and lattice-based assumptions. In a breakthrough result, (Roy, Crypto 2022) introduced a VOLE-PCF over any polynomial-size ring from one-way functions. Roy's construction has been highly influential, but its restriction to polynomial-size rings puts a heavy strain on the efficiency and security of applications that build on it. An efficient VOLE-PCF over exponential-size fields in Minicrypt would have far-reaching implications across secure computation, threshold cryptography, zero-knowledge proofs, and post-quantum signatures. This raises an intriguing question: is there a yet-undiscovered construction that could break through the barriers of Roy's approach and yield VOLE-PCFs over much larger rings from unstructured assumptions? The elegance and simplicity of Roy's VOLE-PCF makes one intuitively expect that it is best possible, but ruling out better constructions has remained elusive so far, and the literature on cryptography has no shortage of examples of intuitively ``best-possible'' constructions that turned out to be suboptimal. In this work, we show that the quest for better VOLE-PCF in Minicrypt is hopeless: we prove that VOLE-PCF over superpolynomial-size fields cannot exist in the random oracle model, and that Roy's VOLE-PCF is optimal up to constants. Our impossibility result extends to pseudorandom correlation generators for VOLEs, and to variants of the VOLE correlation (such as subfield-VOLE).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3597) | 2026-12-23
