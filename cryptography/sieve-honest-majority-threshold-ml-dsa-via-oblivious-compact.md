---
title: "Sieve: Honest-Majority Threshold ML-DSA via Oblivious Compaction of Rejection Checks"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3562"
summary: "Threshold signing for the FIPS 204 Module-Lattice-Based Digital Signature Algorithm (ML-DSA) removes single points of key compromise while passing the unmodified verifier. Preserving the exact FIPS 20"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Threshold signing for the FIPS 204 Module-Lattice-Based Digital Signature Algorithm (ML-DSA) removes single points of key compromise while passing the unmodified verifier. Preserving the exact FIPS 204 signature law keeps unforgeability reducible to the UF-NMA security of ML-DSA with public t_0 in the (quantum) random-oracle model. Rejection sampling is the central obstacle: each attempt tests thousands of secret coordinates, so published honest-majority protocols check all coordinates online or bias masks. Before the message arrives, the uniform mask fixes the coordinates that can fail either secret norm check, about three on average per attempt. Each remaining check is a one-sided test linear in the public challenge. Building on Quorus 2.0, Sieve obliviously compacts these boundary offsets and their signed rotated key rows into L ≤ 49 padded slots, with overflow below 2^-128 per attempt. Online, signers check all slots by opening L masked scalars in one round. For an unbiased key over at most 2^64 committed attempts and at most 2^64 preprocessing batches, total statistical loss stays below 2^-65. The lifetime-128 profile (with 61–64 slots and three verification repetitions) lowers this loss below 2^-128. Sieve signs in three online rounds for 2t + 1 ≤ n ≤ 255 parties against t corruptions. It achieves universally composable security with selective abort (exact up to overflow when all signers follow the protocol) and existential unforgeability reducible to ML-DSA. An optional extension adds online guaranteed output and local blame for n ≥ 3t + 1 under an assumed robust setup. Across all FIPS 204 parameter sets, Sieve sends 3.9–6.6 KB per peer per attempt online and stores 87–159 KB per presignature, while preprocessing dominates traffic at 31–107 MB per party per signature. On an emulated seven-region 1 Gbit/s wide-area network (n ≤ 127; validated on Amazon Web Services for n ≤ 13 on ML-DSA-44 and -65), Sieve measures 340–427 ms median all-to-all latency. Against Quorus 2.0’s three-round lookup variant, it ties in latency at n ≤ 7 and runs 1.05–1.37× faster at n ≥ 31 (up to 2.44× at 100 Mbit/s) with 2.9–3.6× fewer online bytes and 2.1–9.3× less CPU. It is 1.35–2.17× faster than default four-round Quorus 2.0.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3562) | 2026-12-23
