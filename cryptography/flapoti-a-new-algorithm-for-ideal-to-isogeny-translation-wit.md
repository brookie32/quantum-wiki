---
title: "Flapoti: A New Algorithm for Ideal-to-Isogeny Translation with Fixed Ideal"
date: "2026-12-31"
updated: "2027-01-02"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3724"
summary: "Quaternionic ideal-to-isogeny translation is a key building block of SQIsign. In this paper, we propose Flapoti, a new method for ideal-to-isogeny translation that directly uses the smallest equivalen"
last_verified: "2027-01-02"
review_by: "2027-04-02"
stale: false
---

Quaternionic ideal-to-isogeny translation is a key building block of SQIsign. In this paper, we propose Flapoti, a new method for ideal-to-isogeny translation that directly uses the smallest equivalent ideal in the input ideal class. Unlike Qlapoti and Qlapoty, which construct two auxiliary equivalent ideals, Flapoti employs this fixed smallest ideal and constructs only one additional equivalent ideal. Moreover, by decoupling the CVP computation from the sum-of-two-squares computation, Flapoti removes the additional compatibility conditions required in Qlapoty and allows the CVP to be solved with a smaller congruence modulus, thereby increasing the success probability and reducing the computational cost of the norm equation solving procedure. We also provide an optimized implementation of Flapoti and compare it with Qlapoti, Qlapoti+ and Qlapoty. At the protocol level, we introduce a lazy-basis representation that avoids redundant basis actions in KeyGen and Sign. In particular, the experimental results demonstrate that the Flapoti norm-equation solver achieves speedups of 12.138x-28.025x over Qlapoti (1.909x-6.811x over Qlapoty). For the combined cost of one KeyGen and one Sign in SQIsign 3.0, Flapoti achieves speedups of 1.603x-2.296x over Qlapoti (1.031x-1.222x over Qlapoty). With the optimized implementation, these speedups increase to 1.836x-2.600x over Qlapoti (1.180x-1.384x over Qlapoty).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3724) | 2026-12-31
