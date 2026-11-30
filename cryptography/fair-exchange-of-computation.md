---
title: "Fair Exchange of Computation"
date: "2026-11-28"
updated: "2026-11-30"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3093"
summary: "Fair exchange of digital goods enables parties to exchange data for payment without trusting one another. Once delivered, however, the data can be reused or redistributed beyond the agreed purpose. In"
last_verified: "2026-11-30"
review_by: "2027-02-28"
stale: false
---

Fair exchange of digital goods enables parties to exchange data for payment without trusting one another. Once delivered, however, the data can be reused or redistributed beyond the agreed purpose. In this paper, we propose fair exchange of computation, where a seller commits to a private dataset and buyers pay for computations involving this dataset and their own private inputs. We achieve UC security for the joint computation while ensuring fairness: the buyer obtains the output only if the seller obtains an enforceable claim to payment. We provide a generic construction for arbitrary computations and a specialized construction for oblivious pseudorandom functions, with an application to private set intersection. This allows a buyer to pay for the intersection of its private set with the seller's publicly committed set. Our prototype adds 13-19% to the oblivious-evaluation time of the underlying committed-set PSI baseline, with less than 0.1% additional communication.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3093) | 2026-11-28
