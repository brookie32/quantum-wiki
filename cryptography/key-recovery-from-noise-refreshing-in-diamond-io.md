---
title: "Key Recovery from Noise Refreshing in Diamond iO"
date: "2026-12-31"
updated: "2027-01-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3718"
summary: "We give a polynomial-time key-recovery attack on the noise-refreshing procedure of Diamond iO, a lattice-based candidate for indistinguishability obfuscation (iO). Diamond iO adds an error to hide the"
last_verified: "2027-01-01"
review_by: "2027-04-01"
stale: false
---

We give a polynomial-time key-recovery attack on the noise-refreshing procedure of Diamond iO, a lattice-based candidate for indistinguishability obfuscation (iO). Diamond iO adds an error to hide the secret in each refreshed encoding. The secret depends on the whole input, but the error depends only on a prefix. When two evaluations of the same program produce the prescribed encodings at a common prefix, their errors cancel. Under rank and decoding conditions, the public encodings then reveal the decryption key of the underlying fully homomorphic encryption scheme. Correct decryption reveals the hidden input. For two-bit inputs processed one bit at a time, we relate the reliability of refreshing to the security of indistinguishable pseudorandom obfuscation (iPRO). We count a failure if either evaluation deviates from the prescribed encoding at the selected refresh. Under the vector noise budget and negligible sampling, rank and decryption failures, iPRO security requires a failure probability of at least one half, up to a negligible term, in one of two challenge distributions. For our instantiation of the compiler of Branco et al., we can also distinguish equivalent circuits in the pseudorandom oracle model if these conditions hold and refreshing is reliable on both circuit challenges.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3718) | 2026-12-31
