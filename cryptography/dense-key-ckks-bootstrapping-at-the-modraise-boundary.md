---
title: "Dense-Key CKKS Bootstrapping at the ModRaise Boundary"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3333"
summary: "The CKKS scheme supports homomorphic computation over encrypted real and complex numbers, yet its bootstrapping remains the computational bottleneck. CKKS bootstrapping consists of ModRaise, CtS, Eval"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

The CKKS scheme supports homomorphic computation over encrypted real and complex numbers, yet its bootstrapping remains the computational bottleneck. CKKS bootstrapping consists of ModRaise, CtS, EvalMod, and StC, where CtS homomorphically evaluates the inverse of the Discrete Fourier Transform (DFT), requiring numerous key-switching operations and plaintext multiplications at the largest ciphertext modulus. We show that the boundary between CtS and ModRaise can be dissolved for a prefix whose rotations fix the secret. The exact integer equation available right before ModRaise allows plaintext multiplication by real-coefficient polynomials, carried out in the DFT domain via floating-point Fast Fourier Transforms (FFTs) without any level consumption. Combined with the subring encapsulation of Ma et al. (Asiacrypt 2025), the first partial CtS matrix reduces to floating-point FFTs on the ciphertext components, without any key-switching operations. We further improve the subring encapsulation parameters by leveraging the power-of-two modulus of Grafting (CCS 2025) with key-switching based on power-of-two digit decomposition. A smaller subring extends the FFT prefix and narrows the range required of EvalMod at the same nominal wrap-failure target. At four matched nominal wrap-failure targets and output budgets, our bootstrap runs 1.21–1.40× faster than that of Ma et al. with 12–25% smaller evaluation keys. For high-precision bootstrapping, we switch a rounded copy of the ciphertext to a uniform ternary subring key at a fixed 26-bit modulus. The same integer equation lets us transfer the copy's wrap to the original ciphertext. At N=2^{16}, our single-pass bootstraps achieve 41.7 and 82.6 bits of precision in the worst observed slot. At 80 bits, the bootstrap takes 26.3 s with wrap translation and 74.0 s with direct subring encapsulation, both with three application levels. Dense Meta-BTS takes 53.9 s and provides four levels.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3333) | 2026-12-12
