---
title: "How to Guess in Key-Recovery Attacks"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3633"
summary: "Key-recovery attacks prepend or append rounds to a distinguisher, and the recovery cost often determines how many rounds an attack covers. Designing it raises two questions. The first is which key bit"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

Key-recovery attacks prepend or append rounds to a distinguisher, and the recovery cost often determines how many rounds an attack covers. Designing it raises two questions. The first is which key bits to guess. Recent work answers it automatically for attacks that sum a statistic over the data, such as integral and linear attacks, but not for differential and impossible-differential attacks, whose conditions are on pairs of plaintexts and ciphertexts. The second is how to guess: in what order, and with which technique, such as partial sums or the fast Walsh–Hadamard transform (FWHT). Previous automatic tools answer it only for some attack types and in restricted settings, such as partial sums at the cell level. Most key-recovery procedures are therefore still designed by hand, an error-prone process. We find and correct issues in three recent attacks. The 13-round attack on PRESENT-80 by Beyne et al. from ASIACRYPT 2026 does not work as described. The 12-round attack on ARADI by Dunkelman and Ghosh needs about 2^{12} times the claimed memory. The time of the 13-round impossible-differential attack on ARADI by Derbez and Euler from SAC 2025 omits the final exhaustive search. In this paper, we answer the first question for differential attacks and, more generally, for attacks whose conditions are on pairs of plaintexts and ciphertexts, and the second question for all these attacks. We extend the propagation of linear masks to conditions on a pair. This gives sufficient key information for differential and impossible-differential attacks under the actual key schedule. Our greedy algorithm constructs a bit-level guessing order in seconds to minutes. In integral, linear, and zero-correlation attacks, a step updates a table of sums over the data, and we choose partial sums or FWHT for each step. In differential and impossible-differential attacks, a step guesses the key bits of one S-box and filters the pairs. Our tool AutoKR implements both for the key-recovery rounds of a given distinguisher and computes the complete attack cost. With it, we extend the longest previous integral attacks by 1 round, to the first 17-round integral attacks on SKINNY-64-64 and SKINNY-128-128 in the single-tweakey setting and the first 13-round integral attacks on ARADI. On ARADI, our 13-round impossible-differential attack is about 2^{19} times faster than the previous one. Our 14-round weak-key integral attack covers 2^{244} master keys, 2^{27} times as many as the previous 14-round weak-key attack. AutoKR also reproduces the fastest known integral attack on 6-round AES and lowers the time of all four 22- and 26-round chosen-tweak integral attacks on SKINNY from previous work.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3633) | 2026-12-25
