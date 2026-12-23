---
title: "Into the Graph-Verse: 2n/3-Bit Preimage Resistance of the XOR Combiner of HAIFA-Like Hash Functions"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3553"
summary: "In their seminal work in Eurocrypt 2015, Leurent and Wang showed that XORing two Merkle-Damgård (MD) hash functions weakens their preimage resistance. They showed an attack with complexity Tilde{O}(2^"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

In their seminal work in Eurocrypt 2015, Leurent and Wang showed that XORing two Merkle-Damgård (MD) hash functions weakens their preimage resistance. They showed an attack with complexity Tilde{O}(2^{5n/6}) compression function queries. Since then, many improvements have been proposed, with the best known attack achieving complexity Tilde{O}(2^{3n/5}). On the other hand, the best known proof for this construction comes from Hoch and Shamir in 2008 with a birthday bound. Interestingly, out of the proposed attacks, only the original Leurent and Wang attack applies to the HAIFA construction. HAIFA is a strengthened version of MD, where each compression function call also takes the size of the message processed up to that call. This makes the best known attack of complexity Tilde{O}(2^{5n/6}), while the best known bound is the birthday indifferentiability bound. The gap between these two remained open. In this work, we study the problem in the ideal compression function and ideal cipher models. We prove that no attack on the preimage resistance of the XOR of two HAIFA hash functions exists with complexity lower than O(2^{2n/3}). This narrows the gap to the best known attack, and separates HAIFA from MD from the perspective of the XOR combiner. The main contribution of this work (beyond the new bound) is two ideas. The first is the layered graph representation of the query transcript, where internal states are represented by a sequence of bipartite graphs, the vertices of their graphs are connected to each other through a directed acyclic graph. These two types of graphs interact with each other in interesting ways that help the adversary. From the attack perspective, the adversary can be seen as a being navigating this universe of layered graphs, until it lands inside one layer that maximizes its advantage. The second idea is viewing a subset of the directed edges from one layer to the next as a graph homomorphism. The maximum average degree of each layer graph directly impacts the advantage if the adversary lands on that layer, and the adversary can increase the maximum average degree by finding collisions in the queries corresponding to that level. The core assumption that makes this line of reasoning work is that the queries in different layers are independent of other layers.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3553) | 2026-12-22
