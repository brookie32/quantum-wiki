---
title: "Localizing Post-Quantum TLS Authentication Overhead in TLS 1.3: An Empirical Study for Migration Readiness"
date: "2026-12-10"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3300"
summary: "Over the past few years, post-quantum cryptography has moved from a research agenda into a standardization reality, and the discussion has shifted from whether migration is necessary to how deployed s"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Over the past few years, post-quantum cryptography has moved from a research agenda into a standardization reality, and the discussion has shifted from whether migration is necessary to how deployed systems will absorb it. Because the replacement signatures are larger by orders of magnitude, migrating TLS authentication is widely assumed to be expensive. But where does that expense actually fall, on cryptographic computation, on baseline network latency, or on carrying the enlarged material across a constrained link? To answer this, this paper presents a measurement study spanning seven signature schemes across a 557-fold single-signature size range, from 64 B for ECDSA P-256 to 35,664 B for SLH-DSA-192f, over 802.11ac Wi-Fi and Classic Bluetooth BR/EDR, with 30 repetitions per configuration and per-handshake packet capture. Client and server CPU stay within 10 ms per handshake except for SLH-DSA-192f (48 ms); over Bluetooth, handshake duration rises from 0.12 s to 1.25 s and the non-client-CPU residual grows from 71% to 95% of the total. Baseline round-trip time cannot account for this, being a fixed property of a path. Instead, the time spent waiting inside the handshake grows by 7.65 ms per kilobyte carried (R^2 = 0.999 over all 48 signature-KEM pairings, SLH-DSA-192f included), matching the link's measured 0.75 Mb/s capacity rather than its 2.1 Mb/s nominal rate: the path is limited by serializing the enlarged material. On this testbed, a device can therefore pass a CPU-only readiness benchmark while substantial overhead still appears on its constrained path.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3300) | 2026-12-10
