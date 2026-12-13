---
title: "FastPOKÉ-4D: Efficient and Secure Public-Key Encryption via Four-Dimensional Isogenies"
date: "2026-12-13"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3344"
summary: "POKÉ, introduced by Basso and Maino at Eurocrypt 2025, is one of the fastest isogeny-based public-key encryption protocols based on a SIDH-like structure and higher-dimensional representations. Basso "
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

POKÉ, introduced by Basso and Maino at Eurocrypt 2025, is one of the fastest isogeny-based public-key encryption protocols based on a SIDH-like structure and higher-dimensional representations. Basso and Maino also suggested a four-dimensional variant, POKÉ-4D, which has recently attracted attention because of its distinctive security properties. In particular, Moriya observed that the extraction mechanism of the currently known generalized MOXZ adaptive attack does not apply to POKÉ-4D because its masking matrix is scalar. Despite this favorable property, POKÉ-4D suffers from an efficiency bottleneck caused by four-dimensional isogeny computations during key generation and decryption. In this paper, we propose TwinPathGenIso, a new algorithm for generating and evaluating an isogeny that admits an efficient four-dimensional representation while avoiding explicit four-dimensional isogeny computations during key generation. Integrating this acceleration with an explicit POKÉ-4D protocol framework and the quadratic twist trick, we construct FastPOKÉ-4D, an optimized variant of POKÉ-4D. We also establish IND-CPA security in the random oracle model under an explicit computational assumption and analyze the known attack strategies relevant to the construction. We provide a C implementation of FastPOKÉ-4D. For our NIST-I parameter set, FastPOKÉ-4D has public-key and ciphertext sizes comparable to those of POKÉ variants and substantially improves key generation and encryption, at the cost of a more expensive decryption phase. Concretely, it achieves speedups of extcolor{black}{2.83}imes (resp. extcolor{black}{1.90}imes) over POKÉ and extcolor{black}{3.15}imes (resp. extcolor{black}{1.68}imes) over PIKE in terms of key generation (resp. encryption).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3344) | 2026-12-13
