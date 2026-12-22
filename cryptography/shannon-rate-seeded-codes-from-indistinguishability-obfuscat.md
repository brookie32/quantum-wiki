---
title: "Shannon Rate Seeded Codes from Indistinguishability Obfuscation"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3523"
summary: "We study binary error-correcting codes capable of correcting all adversarial error patterns that can be efficiently generated in polynomial time. The goal is to correct a p<1/4 fraction of such errors"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

We study binary error-correcting codes capable of correcting all adversarial error patterns that can be efficiently generated in polynomial time. The goal is to correct a p<1/4 fraction of such errors with rate approaching the Shannon capacity 1-H(p), where H is the binary entropy function. We consider seeded codes where the encoding and decoding procedures share a public random seed, but are otherwise deterministic. Several prior works showed that it is possible to beat information-theoretic bounds in this model, but they did not reach Shannon capacity. Lu, Silbak, and Wichs (CRYPTO '26) constructed secret-key and public-key codes achieving this rate, and gave a heuristic construction of seeded codes in the ideal obfuscation model, but left it open to obtain a standard-model scheme. In this work, we resolve this question. For every constant 0<p<1/2, we first construct such list-decodable codes with rate approaching 1-H(p) and polynomial-size decoding lists, assuming indistinguishability obfuscation (iO) and strongly robust public-key pseudorandom codes. We instantiate the latter under variants of the McEliece assumption. For p<1/4, we then obtain unique decoding by additionally assuming the subexponential security of any one of LWE, DDH, QR, or DCR. These parameters are optimal. The above constructions achieve selective security: the message is selected before the public seed, but the errors may adaptively depend on the seed. In the random-oracle model, we obtain full adaptive security where the message can also depend on the seed. To successfully use iO, we needed to overcome several challenges by developing new technical tools of potentially independent interest. Firstly, we introduce and construct a new notion of puncturable pseudorandom codes. Secondly, we construct new types of evasive obfuscators from one-way functions for interesting predicates.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3523) | 2026-12-22
