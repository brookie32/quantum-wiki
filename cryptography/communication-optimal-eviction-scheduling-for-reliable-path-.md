---
title: "Communication-Optimal Eviction Scheduling for Reliable Path ORAM"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3630"
summary: "Path ORAM is a simple and efficient oblivious RAM scheme that allows a client to access data on an untrusted server while hiding its access pattern. A fundamental question in designing Path ORAM and i"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

Path ORAM is a simple and efficient oblivious RAM scheme that allows a client to access data on an untrusted server while hiding its access pattern. A fundamental question in designing Path ORAM and its variants is how to achieve optimal communication efficiency while guaranteeing reliability. Recently, Chang and Au resolved this question for standard Path ORAM. Nonetheless, their result does not extend directly to variants that use evictions to write data back to the server, as reliability also depends on the eviction schedule. Proving optimality thus requires ruling out all superior alternatives across the vast space of eviction schedules. To date, existing results have established the feasibility of particular eviction schedules but left their optimality unresolved. In this work, we resolve this problem by showing that a single deterministic scheduling rule suffices to achieve optimal communication efficiency. Given an eviction rate (rho), this rule selects eviction paths in reverse-lexicographic order and performs exactly (lfloorrho trfloor) evictions by the end of round (t). For every (Zge2), if a scheduler using only public information can guarantee reliability at rate (rho), so can our rule. It thus suffices to determine the minimum eviction rate for each (Zge2), for which we give an exact characterization and an algorithm to compute it to arbitrary precision. Combining this characterization with our results for (Z=1), we prove that (Z=2) is the unique optimal bucket capacity, with a minimum eviction rate of approximately (0.79848) per access. Compared with standard Path ORAM, this reduces communication by (35.08%).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3630) | 2026-12-25
