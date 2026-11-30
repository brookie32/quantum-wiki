---
title: "The Cost of Additive Reconstruction for Sparse Function Secret Sharing"
date: "2026-11-28"
updated: "2026-11-30"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3094"
summary: "In function secret sharing (FSS), a dealer encodes a function f into two keys, each of which hides f from its holder. With additive reconstruction, each server evaluates its key locally on a public in"
last_verified: "2026-11-30"
review_by: "2027-02-28"
stale: false
---

In function secret sharing (FSS), a dealer encodes a function f into two keys, each of which hides f from its holder. With additive reconstruction, each server evaluates its key locally on a public input x, and the two outputs sum to f(x). Suppose f maps N inputs to a finite abelian group G and is nonzero on at most k inputs. If all answers in any fixed batch of B queries must be correct with probability at least 1-epsilon, we prove that the optimal key length under statistical privacy is Theta(min{N,kB/epsilon}log |G|) bits per server. The lower bound tolerates constant statistical privacy error. Its proof couples keys along a walk whose alternating sum retains entropy at many distinct addresses. We exhibit a samplable distribution of sparse targets for which a short key forces a constant statistical privacy gap. For efficiently generated, computationally private schemes below this threshold, one-way functions follow. Interaction changes the storage requirement. For t-bit XOR payloads with tgelog_2(B/epsilon), the optimal private offline state is Theta((k+B)t) bits per party, even with unrestricted communication and fresh independent private coins. At N=2^{32}, k=256, B=t=32 and epsilon=2^{-16}, a noninteractive key requires more than 80 MiB. A six-round protocol uses 2{,}520 private bytes per party, including its shares of all multiplication triples.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3094) | 2026-11-28
