---
title: "Binius64+1: Zero Knowledge and Straight-Line Extraction in the QROM, with Smaller Proofs"
date: "2026-12-23"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3591"
summary: "Binius64 is a transparent succinct argument over binary fields. Recent proposals for post-quantum authentication of wallets use it as a NIZK, and their security proofs need statistical zero knowledge "
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Binius64 is a transparent succinct argument over binary fields. Recent proposals for post-quantum authentication of wallets use it as a NIZK, and their security proofs need statistical zero knowledge and straight-line true-simulation extractability, with the same simulator, in the quantum random oracle model (QROM). Nobody has proved these properties for Binius64. We define a modified Binius64 and prove both properties for it, in the random oracle model (ROM) and in the QROM, with explicit bounds, also for several relations under one random oracle. The changes that the proofs need are a pad of q+1 coordinates, where q is the number of FRI queries, a stream extension of the transcript, a relation tag and a padding of the transcript points. The other changes make the proofs smaller and faster: the verifier evaluates the public part of the trace itself, small lookup pushforwards are sent as messages, the ring-switching contraction uses only field operations, the integer-multiplication lookup uses 8-bit limbs, the folding schedule is chosen by the serialized cost, Merkle openings are sent as canonical multiproofs, the last codeword is sent through an information set, and grinding comes before the queries. For upstream Binius64 as it is, our proofs give straight-line knowledge soundness and true-simulation extractability in the ROM; for its pad of q coordinates we found neither a proof of zero knowledge nor an attack. On the ten example circuits of Binius64 with the parameters of upstream, our zero-knowledge proofs are 25-59% smaller, and proving and verification take 37-96% and 61-75% less time. On the ZKPoSP relations, on the same machine and with the same parameters as ePrint 2026/1508, our proofs are 35-61% smaller, and proving and verification take 68-88% less time.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3591) | 2026-12-23
