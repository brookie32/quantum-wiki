---
title: "Circuit ORAM Revisited: Tight Bucket Sizes under Practical Eviction Schedules"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3497"
summary: "Circuit ORAM is a tree-based oblivious RAM (ORAM) widely used in secure multi-party computation and trusted hardware. Practical deployments perform two or three full evictions per request, each on the"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Circuit ORAM is a tree-based oblivious RAM (ORAM) widely used in secure multi-party computation and trusted hardware. Practical deployments perform two or three full evictions per request, each on the read path (R) or the next deterministic reverse-lexicographical path (D), omitting the larger buckets and partial read-path eviction assumed by the original analysis. We pinpoint the minimum bucket size Z for which each schedule has an exponential stash tail bound independent of the number of blocks N. In a tree with Lge N/2 leaves, three evictions per request (R+2D or 3D) with Z=2 and two evictions (R+D or 2D) with Z=3 both satisfy Pr[stashge R]le 2(5/8)^R for every request sequence and tie-breaking rule. Both sizes are tight: with one fewer slot and L=Theta(N), after requesting each address once, Theta(N) blocks remain in the stash with overwhelming probability. In particular, 2D with Z=2, the configuration recommended in the original Circuit ORAM paper, incurs a linear stash asymptotically, yet satisfies Pr[stashge R]le(5/8)^{R-2-L/2^{24}} for Nle L. The tiny L/2^{24} shift explains why small stashes suffice at practical sizes. Our bounds are conservative at practical tree sizes, so the empirical methods used in the Path ORAM and Circuit ORAM papers remain valuable for choosing concrete stash capacities.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3497) | 2026-12-21
