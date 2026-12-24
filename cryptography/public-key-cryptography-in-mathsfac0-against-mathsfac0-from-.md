---
title: "Public-Key Cryptography in mathsf{AC}^0 against mathsf{AC}^0 from Circuit Lower Bounds"
date: "2026-12-22"
updated: "2026-12-24"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3554"
summary: "Can public-key encryption be computed by constant-depth circuits, the class mathsf{AC}^0, and still be secure against every constant-depth adversary, with no computational assumption at all? Degwekar,"
last_verified: "2026-12-24"
review_by: "2027-03-24"
stale: false
---

Can public-key encryption be computed by constant-depth circuits, the class mathsf{AC}^0, and still be secure against every constant-depth adversary, with no computational assumption at all? Degwekar, Vaikuntanathan, and Vasudevan (CRYPTO 2016) built pseudorandom generators, secret-key encryption and collision-resistant hash functions in this unconditional mathsf{AC}^0 setting, and they asked whether public-key encryption is possible there as well. We answer their question affirmatively, and our schemes are the first public-key primitives of any kind with this unconditional guarantee. Our schemes are perfectly correct and IND-CPA-secure against every nonuniform mathsf{AC}^0 adversary, while their key generation, encryption and decryption are all mathsf{AC}^0 circuits. In our main scheme, the public key is a tuple of permutations whose product fixes a point, and the secret key is the path of that point through the permutations. This scheme is also lossy and key-private, with pseudorandom ciphertexts, and from its keys we obtain oblivious transfer and secure two-party computation of mathsf{NC}^0 functions, again in mathsf{AC}^0 and without assumptions. Behind these results lies a new average-case circuit lower bound for the problem of deciding whether a product of k permutations of w points fixes a given point. For every k=w^{o(1)} that tends to infinity, circuits of polynomial size and constant depth tell a uniform tuple whose product fixes the point from a uniform tuple whose product moves it with advantage at most w^{-Omega(k)}, and an attack that guesses the secret path shows that this bound is tight up to the constant in the exponent. Moreover, the same argument extends from paths to hosts made of randomly placed disjoint copies of any connected graph of bounded degree, where it hides the parity of random vertex labels on the copy through a given vertex, and this gives a second scheme based on incidence matrices. Note: please see the statement on the first page of the PDF about why this preliminary version is being released now.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3554) | 2026-12-22
