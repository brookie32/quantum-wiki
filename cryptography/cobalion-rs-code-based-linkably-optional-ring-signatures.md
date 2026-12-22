---
title: "CoBaLiOn-RS: Code-Based Linkably-Optional Ring Signatures"
date: "2026-12-19"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3482"
summary: "Linkable ring signatures (LRS) let a member of a group sign anonymously on the coalition's behalf, while allowing any verifier to detect when two signatures were signed by the same individual. We pres"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Linkable ring signatures (LRS) let a member of a group sign anonymously on the coalition's behalf, while allowing any verifier to detect when two signatures were signed by the same individual. We present an advanced post-quantum LRS based entirely on coding-theoretic assumptions. Replacing the Stern-style zero-knowledge proof from the state-of-the-art code-based LRS of Liu and Wang with a CVE-style protocol reduces the soundness error from 2/3 to roughly 1/2, and combining this with the restricted errors of CROSS yields two instantiations: one whose signature size grows linearly in the ring size N, and one that grows logarithmically, at 13.55 + 0.9log_2(N) kB for NIST security level I. Both variants outperform existing code-based proposals for all practical ring sizes, and the logarithmic variant is competitive with leading lattice- and isogeny-based schemes. We prove correctness, anonymity, linkability, and nonframeability in the random oracle model under variants of the restricted syndrome decoding problem. Finally, we introduce extit{opt-in linkability}, a functionality where two rings signed with the same secret key remain unlinkable until the signer voluntarily demonstrates the connection, even across rings instantiated with different parity-check matrices. This grants signers plausible deniability by default, resolving real-world anonymity failures caused by automatic linking, and is the first code-based construction to achieve this property.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3482) | 2026-12-19
