---
title: "A Direct k-out-of-n Oblivious Transfer Protocol with Newton-Basis Queries and Forward-Difference Evaluation"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3693"
summary: "k-out-of-n oblivious transfer allows a receiver to privately retrieve k messages from n messages held by a sender. Existing direct constructions based on root-polynomial selection can incur substantia"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

k-out-of-n oblivious transfer allows a receiver to privately retrieve k messages from n messages held by a sender. Existing direct constructions based on root-polynomial selection can incur substantial post-query response computation, which becomes particularly relevant when reusable preprocessing is limited. Under constrained networks, online communication can further affect end-to-end performance. To address these costs, we propose Direct Newton (DN), a direct k-out-of-n OT protocol for a fixed selection set over a single database, using the group relations of Chou and Orlandi (2015) and a selection polynomial. The receiver encodes the selection polynomial and random masks into k query group elements, from which the sender derives per-record encryption keys and returns a single encrypted database. DN reduces post-query group-valued polynomial evaluation by combining direct Newton-basis queries with forward-difference scanning over consecutive database indices. After initialization, scanning the entire database requires only k(n-1) group additions and no further group scalar multiplications. We prove correctness and privacy under the static semi-honest model, with sender privacy established in the random oracle model under Square-DH and the IND-CPA security of the encryption scheme. A comparison of three implementations of DN shows that forward-difference scanning provides the main computational gain over pointwise evaluation. At k=64 and nin{256,1024}, direct Newton further reduced median full-session time by 11.17%–19.74% relative to power-basis conversion followed by the same scan. Under both tested 80-ms RTT profiles, DN had lower median online time than the IKNP-based implementation in all ten workloads.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3693) | 2026-12-30
