---
title: "Ring Hashing with Memoryless Side Information and the Privacy of Aggregate Openings"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3579"
summary: "Opening additively homomorphic commitments in aggregate reveals the sum of the random masks together with the message total. We study the randomness available to hide individual messages after this di"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

Opening additively homomorphic commitments in aggregate reveals the sum of the random masks together with the message total. We study the randomness available to hide individual messages after this disclosure. For independent ternary inputs with arbitrary memoryless side information, we prove that a uniform matrix over R = 𝔽ₚ[T]/(Tᵈ + 1), with d a power of two and p ≥ 5 prime, attains the second-order privacy amplification limit of unrestricted public-seed extractors under linear lower bounds on the conditional min-entropy and information variance. The estimate is uniform in the prime and the splitting type. For aggregate openings, we identify the exact error of a simulator that samples uniformly on the verification fibre with a joint conditional extraction distance. The sum of two masks then determines the threshold for negligible simulation error and pairwise hiding against static passive coalitions leaving at least two honest participants, for any polynomial number of participants. At d = 1024, with a one-row key and one binary message polynomial, a width of fifteen ternary mask polynomials per participant is necessary and sufficient to achieve statistical distance at most 2⁻¹²⁸ uniformly over 2 ≤ N ≤ 1024, for both p = 12289 and p = 12251. A global second-moment criterion first certifies widths of twenty-three and seventeen, respectively.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3579) | 2026-12-23
