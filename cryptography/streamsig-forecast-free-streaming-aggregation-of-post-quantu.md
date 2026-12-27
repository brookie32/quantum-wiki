---
title: "StreamSig: Forecast-Free Streaming Aggregation of Post-Quantum Signatures for Ethereum"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3625"
summary: "Ethereum's draft design for aggregating post-quantum attestations gives a committee aggregator 2.4 seconds after vote collection to prove and broadcast an aggregate of up to 2,048 hash-based signature"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

Ethereum's draft design for aggregating post-quantum attestations gives a committee aggregator 2.4 seconds after vote collection to prove and broadcast an aggregate of up to 2,048 hash-based signatures. A single proof over all votes cannot start until collection ends. An aggregator can save time by proving groups of votes as they arrive, but a group is fixed once its proof starts. The aggregator must decide when to start and how many votes to include without knowing when the remaining votes will arrive or how many will come. We present StreamSig, an online aggregation algorithm that requires no arrival forecast. Our key observation is that padding in the prover makes proving cost jump at certain group sizes. Even when all 2,048 votes are available, proving 448 of them separately reduces total proving time by 13%, whereas splitting the votes into two equal groups increases it by 13%. StreamSig forms groups just below these jumps and proves each as early as it can. For any arrival sequence, a safety check bounds how far it can finish behind direct aggregation. We implement StreamSig on leanVM. On eight cores, across fourteen synthetic arrival scenarios with 2,048 votes, StreamSig finishes a median of 593 ms earlier than direct aggregation and 322 ms earlier than a two-thirds trigger adapted from an existing Ethereum client. It trails a planner given the exact arrival schedule by only 1 ms in the median. On two cores, direct aggregation takes 3.2 seconds, whereas StreamSig finishes within the 2.4-second budget in three of the four scenarios tested. These results suggest that timely post-quantum signature aggregation is within reach for Ethereum, even for aggregators with only a few CPU cores.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3625) | 2026-12-25
