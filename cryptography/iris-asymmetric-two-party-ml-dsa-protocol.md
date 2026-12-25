---
title: "Iris: Asymmetric Two-Party ML-DSA Protocol"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3589"
summary: "The Module-Lattice-based Digital Signature Algorithm (ML-DSA) has been standardized by NIST in the FIPS 204 standard. Threshold ML-DSA protocols allow a set of parties to jointly sign a message withou"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

The Module-Lattice-based Digital Signature Algorithm (ML-DSA) has been standardized by NIST in the FIPS 204 standard. Threshold ML-DSA protocols allow a set of parties to jointly sign a message without revealing the information of the signing key. Existing protocols focus on the symmetric multi-party setting where each party has similar resources. However, in real-world applications, threshold signature protocols are often used in the asymmetric two-party setting, where a resource-limited client interacts with a powerful server. In this paper, we present a two-party ML-DSA protocol (called Iris) in the asymmetric setting, which is provably secure in the presence of malicious adversaries. Iris exploits the client–server resource asymmetry in three steps. First, it uses asymmetric hyperspherical sampling to increase the client’s local rejection acceptance rate, at the cost of a lower server-side acceptance rate. Second, Iris compensates for this loss with a server-side candidate pool committed via a Merkle tree, increasing the chance that at least one candidate passes the server’s rejection check. Finally, when multiple candidates survive in the server-side check, a risk-aware selector ranks them using the client’s public target distribution and selects the candidate with the lowest estimated failure risk. Together, these techniques shift candidate generation and selection work toward the server, reducing communication and client computation at the cost of additional server computation. We implemented the two-party protocol Iris, which takes 12.76 KB of communication and 85.92 ms of runtime on average to generate a single valid ML-DSA-44 signature. Compared with the state-of-the-art threshold ML-DSA protocol Mithril (USENIX Security 2026), Iris improves the average communication and client-computation efficiencies for generating one valid signature by a factor of 4.34 sim 6.30imesand 6.02 sim 8.31imes, respectively. Furthermore, Iris improves the throughput by 3.93 sim 5.19imes over LAN and 1.46 sim 2.67imes over WAN.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3589) | 2026-12-23
