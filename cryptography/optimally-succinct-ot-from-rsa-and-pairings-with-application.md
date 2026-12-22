---
title: "Optimally Succinct OT from RSA and Pairings, with Applications to Laconic PSI"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3545"
summary: "We present group-based protocols for oblivious transfer (OT) and related primitives that minimize communication cost while remaining competitive in terms of local computation. - Chosen-Receiver Batch "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

We present group-based protocols for oblivious transfer (OT) and related primitives that minimize communication cost while remaining competitive in terms of local computation. - Chosen-Receiver Batch OT with O(1) Group Elements. We construct the first protocol that realizes n random OTs while communicating only a constant number of RSA group elements, as well as a protocol with the same feature from bilinear maps. Moreover, these protocols only require a single round, and support chosen-receiver inputs without additional communication. Concretely, given a CRS setup, our protocols communicate only two group elements. For the common use case of generating 128 base OTs for OT extension, our RSA-3072 based protocol requires 8imes less communication and 1.5imes less computation compared to state-of-the-art OT protocols using the P-384 curve, at the cost of a global CRS setup consisting of a single RSA modulus. - Practical Rate-1 OT, OLE, and Laconic PSI. We obtain the first concretely efficient "rate-1" batch OT from RSA. Our protocols realize n bit-OTs with 2n+o(n) bits of communication, are black-box in the underlying primitives, and provide typical throughput of thousands of OTs per second on a single CPU core. This generalizes to rate-1 OLE over Z_m for a smooth modulus m. Our pairing-based protocol is based on a succinct flavor of VOLE, which beyond OT, leads to a laconic private set intersection (PSI) protocol with a communication of just two group elements on top of the cost of insecure hashing. In comparison, the recent laconic PSI of Bhadauria et al. (ASIACRYPT 2026) is a constant factor away from the cost of insecure hashing, and with an additive overhead of Theta(lambda) group elements. Our protocol further supports malicious security (in the generic group model) at the cost of slightly longer hashes. Our results are inspired by new connections between OT and projective pseudorandom generators, as recently put forth by Applebaum et al. (STOC 2023). In turn, we obtain new constructions of projective PRGs from Power DDH and from pairings.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3545) | 2026-12-22
