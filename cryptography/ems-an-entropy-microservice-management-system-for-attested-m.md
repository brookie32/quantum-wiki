---
title: "EMS: an entropy microservice management system for attested multi-source randomness"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "cryptography"
tags: [cryptography, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.31758"
summary: "arXiv:2612.31758v1 Announce Type: new Abstract: It is well known that random bits close to uniform can be extracted from an imperfect source, provided that the source contains somewhat more unpredicta"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.31758v1 Announce Type: new Abstract: It is well known that random bits close to uniform can be extracted from an imperfect source, provided that the source contains somewhat more unpredictability, measured by its min-entropy, than the number of bits taken out. In this paper we describe the Entropy Microservice Management System (EMS), a service that applies this principle to several quantum and classical sources of randomness at once. EMS collects samples from the sources, checks them with continuous health tests, and releases m random bits once the min-entropy credited to the collected samples reaches m + 160 bits. Each response comes with a digitally signed receipt that names the sources used and the credited min-entropy, so that the origin of the bits can be checked later. We show that, when the samples of several sources are combined in a way that keeps each of them recoverable, the combined input is at least as unpredictable as the best single source. As an application, we obtain a simple rule for how many bytes to take from each source so that one uncompromised source is sufficient. We also report measurements of the running service: the time spent on each step of a 32-byte request (about 10 {mu}s to produce the bits and 28 {mu}s to sign the receipt with a conventional signature scheme, or 0.82 ms with a post-quantum scheme), the min-entropy credited for seven combinations of sources, a check of 1000 consecutive outputs of the public randomness beacon of the service, and samples taken with error-detecting codes on a 54-qubit superconducting quantum processor.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.31758) | 2026-12-22
