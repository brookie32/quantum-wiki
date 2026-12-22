---
title: "Comply or Disconnect: Early-Stopping Broadcast for Any Dishonest Majority"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3540"
summary: "Deterministic broadcast protocols among n parties tolerating t corruptions require min{f+2,t+1} rounds, where fle t is the actual number of corruptions in an execution of the protocol. For a dishonest"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Deterministic broadcast protocols among n parties tolerating t corruptions require min{f+2,t+1} rounds, where fle t is the actual number of corruptions in an execution of the protocol. For a dishonest majority, earlier protocols with polynomial communication need O(min{f^2,t}) rounds, unless a constant fraction of the parties is honest. We present a broadcast protocol that tolerates any number t<n of corruptions, assumes only a plain PKI, has polynomial communication and computation, and in which every honest party terminates within 8f+2lceillog_2(f+1)rceil rounds if fge1, and within 4 rounds if f=0. Our main technical tool is a state exchange protocol, in which every party signs its entire state in every round, so that a corrupted party is either forced to follow the protocol or loses the trust of the honest parties. On top of state exchange, the parties run epochs of doubling length in the style of Dolev and Strong, and terminate at the latest in the first epoch that is longer than the actual number of corruptions.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3540) | 2026-12-22
