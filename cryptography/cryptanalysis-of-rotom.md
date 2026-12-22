---
title: "Cryptanalysis of Rotom"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3517"
summary: "Rotom is a family of tweakable block ciphers for 32-bit microcontrollers, published in TCHES 2027. Its S-box is built from modular multiplication, and its tweakey schedule reuses the same nonlinear an"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Rotom is a family of tweakable block ciphers for 32-bit microcontrollers, published in TCHES 2027. Its S-box is built from modular multiplication, and its tweakey schedule reuses the same nonlinear and linear layers as the data-processing part. We present the first third-party cryptanalysis of Rotom. A tweak difference enters an S-box in both the data-processing part and the tweakey schedule, and the two output differences can cancel. Our related-tweak attacks exploit this cancellation, which the designers' bounds on single characteristics do not capture. On 3 rounds of Rotom-128, we obtain truncated-differential, boomerang, and differential-linear distinguishers, and we verify them experimentally end to end. A mixed-difference boomerang combines internal XOR differences with modular ciphertext differences and covers both the input-side and the output-side whitening. The truncated-differential and boomerang distinguishers also give key-recovery attacks on 3-round Rotom-128. We extend the differential-linear distinguisher to a key-recovery attack on 4 rounds of Rotom-128 without output-side whitening, with about 2^{102} queries and 2^{110} encryptions. In the single-tweak setting, an integral property gives a key-recovery attack on 4 rounds of Rotom-256 without whitening, with 2^{17.58} chosen plaintexts and 2^{152} encryptions. These complexities are below the designers' claims of time 2^{112} and 2^{240} for up to 2^{128} data. The 4-round differential-linear attack lies between the designers' estimate of 3 attacked rounds with whitening and their more conservative estimate of 5. All our results concern reduced-round instances, and the full-round variants keep a margin of at least 2 rounds.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3517) | 2026-12-21
