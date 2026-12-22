---
title: "A Sharp Communication Threshold for One-Round Private Lookup and Multiplication"
date: "2026-12-21"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3516"
summary: "We determine when n servers can privately look up and multiply entries from dge 2 tables of N rows in a single simultaneous online round with sublinear communication. The tables are stored in packed S"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

We determine when n servers can privately look up and multiply entries from dge 2 tables of N rows in a single simultaneous online round with sublinear communication. The tables are stored in packed Shamir shares of degree r=k+t-1 (holding k slots with privacy against t passive corruptions), the common row index is XOR-shared among the servers, and the parties must output fresh additive shares of the slotwise product over a binary extension field. For fixed parameters (n,t,k,d,q), sublinear one-round communication is achievable if and only if 2r0, including distributed setup. Our lower bounds combine a correctness-based cut argument with a privacy-based comparison across different addresses, while the upper bounds interpolate first in the address bits and then in the storage variable. Even inside the sublinear one-round regime, a second online round yields a nearly linear saving for both two and three tables: for any fixed arepsilon>0, there exist both two-table (privacy-driven, below direct interpolation degree) and three-table (correctness-driven, at the degree boundary) regimes where C_1=o(N) yet C_1/C_2=Omega(N^{1-arepsilon}). Moreover, single-round communication is sharply non-composable: at (n,t,k,d)=(9,2,3,2), two independent single-table lookups take O(N^{1/2}) bits in one round and known-address multiplication takes O(1) bits in zero online rounds, yet composing them in one round forces Omega(N^{2/3}) bits.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3516) | 2026-12-21
