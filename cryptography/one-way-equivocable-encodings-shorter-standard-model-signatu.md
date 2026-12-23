---
title: "One-Way Equivocable Encodings: Shorter Standard-Model Signatures from DDH and LWE without Lattice Trapdoors"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3551"
summary: "Short signatures without random oracles are known from RSA, pairings and lattices. In pairing-free groups of prime order the first such scheme was given only recently, by Catalano, Frasca and Giunta ("
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

Short signatures without random oracles are known from RSA, pairings and lattices. In pairing-free groups of prime order the first such scheme was given only recently, by Catalano, Frasca and Giunta (CFG, EUROCRYPT 2026), from DDH. Its signatures consist of about nine field elements, and a follow-up work (CFG^+) reduced them to about six. In this paper we generalize (and simplify) the methodology behind these schemes. First, we introduce one-way equivocable encodings, which capture the function families of CFG and CFG^+, and show that any such encoding yields signatures in the standard model. Our security proof is considerably simpler and provides a new argument to switch trapdoors without the leftover hash lemma, which we see as a technical contribution of independent interest. We then instantiate equivocable encoding from either DDH or LWE. Under DDH, we obtain signatures as short as 2.25 field elements secure against 2^{64} signing queries. The scheme naturally extends to k-Rank DDH (with signatures slightly larger than 2k field elements), and has a verification key about six times smaller than that of CFG^+. Under LWE, we obtain stateless signatures that do not require lattice trapdoor or Gaussian sampling, and consist only of about 25,KiB at 128 bits of security. However, the resulting verification key is very large (about 18,TB) and thus see this scheme mainly as a feasibility result.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3551) | 2026-12-22
