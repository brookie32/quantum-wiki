---
title: "Practical Semi-Free-Start Collisions for 41- and 42-Step SHA-256"
date: "2026-12-23"
updated: "2026-12-25"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3565"
summary: "We present explicit, independently verifiable practical semi-free-start (SFS) collisions for 41-step and 42-step SHA-256 (NIST FIPS PUB 180-4) with full 256-bit compression output including Davies-Mey"
last_verified: "2026-12-25"
review_by: "2027-03-25"
stale: false
---

We present explicit, independently verifiable practical semi-free-start (SFS) collisions for 41-step and 42-step SHA-256 (NIST FIPS PUB 180-4) with full 256-bit compression output including Davies-Meyer feed-forward. These witnesses extend the 39-step record of Li et al. (EUROCRYPT 2024 / J. Cryptology 2026) and the recent 40-step practical SFS collisions reported by CipherMind Lab at Shandong University and by Gong et al. (Cryptology ePrint Archive 2026/3538) by up to two steps. For each step count, we give the common 256-bit chaining value, two distinct 512-bit message blocks, their matching 256-bit compression output, and a concise overview of the shifted local-collision structure. The machine-readable witnesses, complete step-by-step differential trails, and a standalone verification script are publicly available at https://github.com/whycreeper/sha256-sfs-collisions. Full details of the search methodology will appear in the full version of this work.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3565) | 2026-12-23
