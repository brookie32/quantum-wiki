---
title: "How many quadratic APN functions are there in dimension eight?"
date: "2026-11-28"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3106"
summary: "Millions of extended-affine (EA) classes of quadratic almost perfect nonlinear (APN) functions on F_2^8 are known, but not how many exist. The simplest estimates assume that a random search finds ever"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

Millions of extended-affine (EA) classes of quadratic almost perfect nonlinear (APN) functions on F_2^8 are known, but not how many exist. The simplest estimates assume that a random search finds every class with about the same probability. This does not hold. Earlier searches use filters that favour some classes, and classes differ in size. We give a sampler that gives every quadratic APN function on F_2^8, up to affine terms, the same expected number of draws, so each class is drawn in proportion to its size. We call it the uniform sampler. It builds on the variable approach of Beierle, Langevin, Leander, Polujan and Rasoolzadeh, and we give an implementation for CPUs and one for GPUs. We made 104,176,566 draws. Of these, 34.47% fell outside the published classes. We found 2,000,780 new classes, in addition to the 3,812,868 published ones. A class invariant proves them pairwise inequivalent. Each new class was drawn about 17.9 times. In a model of independent draws, the probability that a value of the invariant was missed is estimated to be at most 0.0020. If the invariant also separates the classes, 5,813,648 is likely the number of classes. By an exhaustive search, assuming no hash collision, every function with a linear self-equivalence of prime order has the invariant of one of 12,775 published classes. No known class is CCZ-equivalent to a permutation. We also show that xorshift64, a random generator linear over F_2, biases the sampler. All code, the class database and the summary data are public.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3106) | 2026-11-28
