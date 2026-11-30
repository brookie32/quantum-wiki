---
title: "Cryptanalysis of Higher-Dimensional Module Actions via Twisting and Genus Theory"
date: "2026-11-28"
updated: "2026-11-30"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3096"
summary: "The action of the class group of an order R in an imaginary quadratic field on the set of R-oriented elliptic curves was recently generalised to higher dimensions in two ways. The first construction, "
last_verified: "2026-11-30"
review_by: "2027-02-28"
stale: false
---

The action of the class group of an order R in an imaginary quadratic field on the set of R-oriented elliptic curves was recently generalised to higher dimensions in two ways. The first construction, due to Robert, considers R-ideals as rank-1 Hermitian modules and generalises this to rank-r modules over R, with MIKE relying on rank 2. The main advantage is that Kuperberg's algorithm no longer applies. The second construction uses the Shimura class group of a quartic CM order, so it is still a class group action and Kuperberg still applies. The group, however, is much larger than in the quadratic case. In this paper we cryptanalyse both generalisations using Galois twists and genus theory. Galois twists: For rank-2 module actions, we show that, by twisting with complex conjugation, we can still use Kuperberg to recover the Steinitz class of the secret module in quantum subexponential time, thus revealing partial information. For instance, this can be used as a DDH distinguisher. For the Shimura class group action, if the Galois group of the CM field is C_2 imes C_2, we show how a Galois twist allows one to reduce vectorisation to two instances over imaginary quadratic subfields, assuming the base surface is invariant under this twist. The security is therefore determined by the size of the larger of the two elliptic-curve class groups rather than by the product of their sizes, and this instantiation offers no benefit over simply using elliptic curves. Genus theory: For both the module action and the Shimura class group action, we show how to generalise the genus theory attack on elliptic curves. The non-trivial quadratic characters are determined, as in dimension one, by ramification, and we show how these characters can be evaluated using Weil pairings. When such non-trivial characters exist and are efficiently computable, they immediately result in a classical polynomial-time distinguisher for the respective DDH problems. MIKE admits no non-trivial characters at all, and among the quartic instantiations the C_2 imes C_2 one resists while, heuristically, the others do not for most parameter choices. When instantiating these schemes, parameters should therefore be chosen so that no such characters exist.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3096) | 2026-11-28
