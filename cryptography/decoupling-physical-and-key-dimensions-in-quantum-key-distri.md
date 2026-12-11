---
title: "Decoupling physical and key dimensions in quantum key distribution"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "cryptography"
tags: [cryptography, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16702"
summary: "arXiv:2612.16702v1 Announce Type: new Abstract: Quantum key distribution (QKD) creates cryptographic keys secured by the laws of physics. High-dimensional (HD) QKD encodes photons in D>2 modes, increa"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16702v1 Announce Type: new Abstract: Quantum key distribution (QKD) creates cryptographic keys secured by the laws of physics. High-dimensional (HD) QKD encodes photons in D>2 modes, increasing the key and the tolerable error rates. However, every additional mode brings extra noise, so HD QKD outperforms qubit-based QKD only over short distances. With the key dimension fixed before transmission, this trade-off has been regarded as intrinsic. Nonetheless, here we show that this is actually not the case. We introduce a second sifting step that decouples the key dimension from the physical dimension. After the conventional basis sifting, Alice now announces a random subset of d outcomes containing her symbol; Bob keeps the round only if his outcome is in it, so the key dimension d is chosen after the measurement. This strategy keeps every correct detection and removes a fixed fraction of errors, at the cost of revealing log_2(D/d) bits. The resulting effect is that HD QKD can now also reach longer propagation distances than qubit-based QKD. Thus, confirming the intuitive idea that HD-QKD should have better performance in realistic scenarios. This second sifting strategy is tailored to work with any decoy-state BB84-like protocol generating composable secure finite-keys. Thus, it can be incorporated into any already deployed QKD system to increase its performance. For instance, considering realistic operating parameters of modern 4D-QKD systems, second sifting yields 70% more net key from the same acquired data.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16702) | 2026-12-11
