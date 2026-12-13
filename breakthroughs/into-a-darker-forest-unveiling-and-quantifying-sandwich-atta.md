---
title: "Into a Darker Forest: Unveiling and Quantifying Sandwich Attacks on Solana"
date: "2026-12-11"
updated: "2026-12-13"
source: "agent"
category: "breakthroughs"
tags: [breakthroughs, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3316"
summary: "Among various Maximal Extractable Value (MEV) activities, sandwich attacks are widely regarded as particularly harmful, as attackers profit directly at the expense of their victims. Solana, a high-thr"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Among various Maximal Extractable Value (MEV) activities, sandwich attacks are widely regarded as particularly harmful, as attackers profit directly at the expense of their victims. Solana, a high-throughput and low-fee blockchain, presents a fundamentally different environment for sandwich attackers and their victims compared with Ethereum and other blockchains: it has no public transaction mempool, grants validators full control over transaction ordering, and follows a deterministic block leader schedule. However, the literature on sandwich attacks on Solana remains scarce, leaving this extit{darker forest} largely underexplored. This work presents the first systematic study of sandwich attacks on Solana. Given the complexity of the Solana ecosystem, we first develop a methodology that captures multiple sandwich variants and distinguishes intentional sandwich attackers from high-frequency traders and other coincidental traders. Applying these techniques to 23.6 billion transactions from a recent three-month snapshot, we construct a high-confidence dataset of sandwich attacks on Solana. Our quantitative analysis reveals an active and evolving ecosystem that generated 2.8$M in profits during the observation window. Finally, we propose, for the first time, two mechanisms through which attackers leverage validator privileges to gain an advantage in executing sandwich attacks, accounting for a substantial share of the total profits. These findings shed light on the actors lurking in Solana's darker forest.



## Related
- [[when-does-being-selfish-pay-off-temporal-composability-and-p|When Does Being Selfish Pay Off? Temporal Composability and Profitability in Selfish Mining]]

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3316) | 2026-12-11
