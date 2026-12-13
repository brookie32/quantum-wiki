---
title: "Multi-Party Distributed Point Functions From Bilinear Groups"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3301"
summary: "A point function evaluates to a (possibly nonzero) value at a single distinguished point and to zero everywhere else. A multi-party distributed point function (DPF) distributes a point function among "
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

A point function evaluates to a (possibly nonzero) value at a single distinguished point and to zero everywhere else. A multi-party distributed point function (DPF) distributes a point function among multiple parties in the form of functional shares, such that even if an adversary corrupts all but one of the parties, it learns nothing about either the distinguished point or the associated value. DPFs are a fundamental primitive with numerous applications, including private information retrieval and writing, private set intersection, and efficient multi-party computation. A central question driving recent research on DPFs is whether they can be constructed efficiently from assumptions weaker than those that imply fully homomorphic encryption or program obfuscation. In this paper, we propose a novel multi-party DPF based on bilinear groups that satisfies security against all-but-one corruption. Under the symmetric external Diffie-Hellman (SXDH) assumption for pairings whose target groups admit iterated multiplication in NC^1, our construction for P parties has a per-party share size of widetilde O_lambda(P^{4/3}dot N^{1/6}), where N denotes the input domain size and lambda denotes the security parameter. For three or more parties, previously known DPFs that are secure against all-but-one corruption and based only on one-way functions or only on the decisional Diffie-Hellman (DDH) assumption have at least square-root dependence on the domain size. Our construction combines two ingredients. The first is a multi-party DPF with additive outputs and share size widetilde O_lambda(P^2dot N^{1/4}), built from two-party homomorphic secret sharing instantiated in the pairing target group. The second is a compiler that can turn any multi-party DPF with additive outputs and share size S on a domain of size lceil N^{2/3}P^{-8/3}rceil into a DPF over the target group of a pairing on a domain of size N with share size O_lambda(S+P^{4/3}dot N^{1/6}). As an application, we obtain multi-server private information writing with widetilde O_lambda(P^{4/3}dot N^{1/6}) upload per server. Concurrent work by Zyskind achieves cube-root dependence on the domain size under DDH and fourth-root dependence under SXDH in the all-but-one corruption setting.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3301) | 2026-12-11
