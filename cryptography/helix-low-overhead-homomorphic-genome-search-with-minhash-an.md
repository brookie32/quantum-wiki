---
title: "HElix: Low-Overhead Homomorphic Genome Search with MinHash and Bloom Filters"
date: "2026-11-29"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3114"
summary: "HElix is a framework for private genomic queries with homomorphic encryption, in which a client compares its DNA sample with a remote repository while neither party reveals its data. For sequence simi"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

HElix is a framework for private genomic queries with homomorphic encryption, in which a client compares its DNA sample with a remote repository while neither party reveals its data. For sequence similarity, the client sends a 1-bit MinHash signature under additively homomorphic encryption, and each similarity score is one polynomial product with a database signature. For k-mer membership, HElix evaluates polynomial-aligned blocked Bloom filters with TFHE. Longer 1-bit signatures are proven more accurate than wider fingerprints at equal encrypted size. Both protocols protect their responses against semi-honest parties. On 400 held-out iDASH 2021 genomes, HElix matches the 100% classification accuracy of SIG-DB, with up to 1{,}400imes faster server evaluation and 4{,}091imes smaller uploads on the same hardware at matched similarity error. Compared with the batched CKKS protocol of Akavia et al., which reports 1.08 s of server time per batch of 2{,}048 genomes, HElix answers one query in 3.06 ms and uploads 8.6 to 27.3 times less data per genome. For membership with 2^{24} and 2^{28} stored items, HElix uploads about 510 times less data than Cong et al.'s released unbalanced private set intersection code and answers 1.5 to 1.6 times faster.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3114) | 2026-11-29
