---
title: "Continuously Non-Malleable Codes in Three Split States"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3687"
summary: "Non-malleable codes encode a message in such a way that a tampered codeword decodes either to the original message or to an unrelated one. Continuously non-malleable codes (Faust, Mukherjee, Nielsen a"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Non-malleable codes encode a message in such a way that a tampered codeword decodes either to the original message or to an unrelated one. Continuously non-malleable codes (Faust, Mukherjee, Nielsen and Venturi, TCC 2014) keep this guarantee even if the adversary tampers many times with the same codeword, until the first invalid codeword causes a self-destruct. We focus on the split-state model, where the codeword consists of several states that are tampered with independently. Against unbounded adversaries two states are impossible, whereas the best previous construction (Aggarwal et al., EUROCRYPT 2019) requires eight. We show that the minimal number of states is three, with an explicit and efficient code. Its codewords are triples (x,y,xy) of elements of SL_2(F), for a finite field F of characteristic 2, such that a two-source non-malleable extractor applied to (x,y) outputs a string of zeros followed by the message. For states of n bits, the code has constant rate, and error 2^{-Omega(n)} against 2^{Omega(n)} non-persistent tampering queries, even when each answer reveals the whole tampered codeword. Encoding and decoding take polynomial time given a prime of Theta(n) bits as a public parameter, which does not need to be trusted. A variant without public parameters has rate Theta(1/log n), and error 2^{-Omega(n/log n)} against 2^{Omega(n/log n)} queries. We also show that every code with this security tolerates bounded leakage from the states, interleaved with the tampering queries: up to Omega(n) bits for our first code, and Omega(n/log n) bits for the variant. The proof limits, by Hölder's inequality, how finely the tampering queries can split what the adversary knows, and it uses the non-commutative Balog–Szemerédi–Gowers theorem of Tao. Finally, we show that in every secure 3-state code any two states determine the third, and that a random sparse code with this structure is secure.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3687) | 2026-12-30
