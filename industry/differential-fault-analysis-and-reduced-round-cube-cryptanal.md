---
title: "Differential Fault Analysis and Reduced-Round Cube Cryptanalysis of Draco V1"
date: "2026-11-29"
updated: "2026-12-02"
source: "agent"
category: "industry"
tags: [industry, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3118"
summary: "Lightweight stream ciphers such as Draco V1 reduce volatile storage by keeping the internal state small and reusing key bits dur- ing keystream generation. This design motivates 2 questions: what alge"
last_verified: "2026-12-02"
review_by: "2027-03-02"
stale: false
---

Lightweight stream ciphers such as Draco V1 reduce volatile storage by keeping the internal state small and reusing key bits dur- ing keystream generation. This design motivates 2 questions: what alge- braic relations remain after reduced initialization, and what can single- bit faults reveal after full initialization? We address these questions using chosen-IVqueriesanddifferentialfaultanalysis,respectively.Forreduced initialization, exact Boolean differentiation and intermediate-state iden- tities yield a 36-dimensional cube whose sum equals a key bit after 103 rounds. An invertible change of cube coordinates and exhaustive coeffi- cient calculations establish an 11-dimensional zero-sum relation after 105 rounds, with data complexity 211 chosen IVs. A 4-dimensional constant- 1 relation at 100 rounds requires only 16 chosen IVs. Independent-key experiments identify nonconstant cube sums through 109 rounds. A 19- dimensional cube at 108 rounds has a zero sum on 95.032% of 65,536 test keys; an 18-dimensional cube at 109 rounds gives 62.627%, with 4 times the IV cost of the 16-dimensional alternative. For full initial- ization, we evaluate fault-location classifiers and SAT-based recovery as separate tasks. A wide multilayer perceptron attains 28.88% unique top- 1 accuracy on 131,072 test traces from disjoint key–IV groups. With exact fault locations and correct values of 11 state bits supplied, 1 of 11 adaptively selected 7-fault trials yields a verified full-key recovery with replay and uniqueness checks. Its cost excludes acquisition or ex- haustive guessing of the supplied information. These results characterize reduced-initialization algebraic relations and conditional fault recovery; a chosen-IV attack on the full 512-round cipher is not established.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3118) | 2026-11-29
