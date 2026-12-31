---
title: "The Control Freak Problem"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3708"
summary: "Consider a controller that wants to know whether a message between two AI agents got through, and suppose that the controller itself chose the message. If neither agent has private state, the controll"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Consider a controller that wants to know whether a message between two AI agents got through, and suppose that the controller itself chose the message. If neither agent has private state, the controller can tell. If both have private randomness, they can communicate covertly. But what if only the receiver, Bob, has private randomness and the controller sees the entire computation of the sender, Alice? With ordinary public-key encryption, the controller knows that Bob can decrypt every message sent by Alice. We give two alternative protocols in which Bob recovers the message half the time, but the controller cannot tell when he succeeds. One uses lossy trapdoor functions and the other private information retrieval with short answers. On failure, both protocols provide information-theoretic protection against full message recovery, even given Bob's private state. With only computational hiding, such protocols still imply semi-honest oblivious transfer. For key agreement, it suffices that recovery on failure be hard given only the transcript.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3708) | 2026-12-30
