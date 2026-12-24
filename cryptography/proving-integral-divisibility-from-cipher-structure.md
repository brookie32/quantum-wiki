---
title: "Proving Integral Divisibility from Cipher Structure"
date: "2026-12-23"
updated: "2026-12-24"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3558"
summary: "In integral cryptanalysis, a zero-sum property tells us that a selected linear combination of output bits equals 1 an even number of times over a given input structure. We study how the structure of a"
last_verified: "2026-12-24"
review_by: "2027-03-24"
stale: false
---

In integral cryptanalysis, a zero-sum property tells us that a selected linear combination of output bits equals 1 an even number of times over a given input structure. We study how the structure of a cipher lets us prove divisibility by higher powers of 2, and how the choice of inputs affects the data complexity and round coverage of integral distinguishers. For AES, we prove that the count is divisible by 2^k for every key and every nonzero output mask when any kin{2,3} bytes on one input diagonal are active over 3 full rounds. The same divisibility holds over 4 full rounds when any k full diagonals are active. For 6-round Rijndael, we obtain stronger bounds on the 2^{160} chosen plaintexts already used by known integral distinguishers. For selected output masks, we raise the divisor from 2 to 8 for Rijndael-192 and from 2 to 4 for Rijndael-256. In each variant, our results also cover four more output columns. To prove divisibility bounds automatically, we develop models that track the Hamming weight of monomial masks within each word or cell. In all six comparisons on 8-round ARADI, our word-level model proved divisibility by 4 in under 10 milliseconds of solver time, while the bit-level model reached the 60-second limit. For 5-round Ascon, we raise the divisor for one output bit from 2^{60} to 2^{98} on the same 2^{319} input states. For 6 rounds on 2^{64} input states, the algebraic degree gives a divisor of 2^5. We improve it to 2^8 for 192 output bits and 2^7 for the remaining 128. For tweakable block ciphers, we ask how many queries a known integral property requires when we can choose the tweaks. We reduce the data complexity of known distinguishers for SKINNY, Deoxys-BC, and ForkSKINNY by factors of up to 2^{16} while preserving the original plaintext structures. Allowing the plaintexts to depend on the tweak increases the reduction to 2^{24} for 6- and 7-round Deoxys-BC-384. We also use dependencies between S-box inputs to search for longer distinguishers. We extend the previous results by 1 round, from 15 to 16 rounds for SKINNY-64-128, from 17 to 18 for SKINNY-64-192, and from 18 to 19 for ForkSKINNY-64-192. Accounting for these dependencies in our SAT model for monomial prediction also lets us prove zero-sum properties that the standard SAT model missed. We experimentally verified our divisibility results on input structures requiring up to 2^{32} queries.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3558) | 2026-12-23
