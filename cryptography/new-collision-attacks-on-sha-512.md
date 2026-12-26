---
title: "New Collision Attacks on SHA-512"
date: "2026-12-23"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3595"
summary: "SHA-512 is the 64-bit member of the NIST SHA-2 hash family (FIPS PUB 180-4). Evaluating collision resistance on step-reduced SHA-512 is essential for understanding its remaining security margin. Previ"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

SHA-512 is the 64-bit member of the NIST SHA-2 hash family (FIPS PUB 180-4). Evaluating collision resistance on step-reduced SHA-512 is essential for understanding its remaining security margin. Previous practical standard-IV collisions on SHA-512 reached 36 steps, while attacks on 37-, 38-, and 39-step SHA-512 remained theoretical at 2^{75.2}, 2^{99.0}, and about 2^{101} compressions. In this paper, we present the first practical standard-IV collision attacks on 37- and 38-step SHA-512, together with an improved theoretical collision attack on 39-step SHA-512. First, for 37 and 38 steps, we construct new message-difference structures that end one step earlier than previous work. We pair them with a SAT-based characteristic search that fixes early A-word differences to zero and controls the step-12--17 conditions at 38 steps. Second, we design dedicated message-modification and table-matching algorithms for both step counts: fast early-abort filtering on CV[0] at 37 steps, and cache-grouped window-bitmap matching at 38 steps. These methods reduce the collision search complexity to 2^{52.39} compressions (99.29ext{ MiB}) at 37 steps and 2^{53.58} compressions (7.06ext{ GiB}) at 38 steps, verified by concrete colliding message pairs. Finally, for 39-step SHA-512, we extend two-word (W_{16}, W_{17}) pinning to 64-bit words by pairing a targeted SAT characteristic search with a free A_3 choice and a bucketed bit-by-bit search, reducing the collision complexity to 2^{93.01} compressions (40ext{ MiB}, zero precomputation), verified by a concrete 39-step semi-free-start collision matching the exact fixed intermediate state of our attack.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3595) | 2026-12-23
