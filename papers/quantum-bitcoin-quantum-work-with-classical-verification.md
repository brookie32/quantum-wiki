---
title: "Quantum Bitcoin: Quantum Work with Classical Verification"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.36291"
summary: "arXiv:2612.36291v1 Announce Type: new Abstract: Proof of work (PoW) is central to the security of many cryptocurrencies such as Bitcoin. In such systems, PoW enables new blocks of transactions to be v"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.36291v1 Announce Type: new Abstract: Proof of work (PoW) is central to the security of many cryptocurrencies such as Bitcoin. In such systems, PoW enables new blocks of transactions to be validated and added to the blockchain. A PoW puzzle may require significant computational work to solve, but its solution can be verified quickly. A proof of quantum work (PoQW) is a puzzle designed so that generating a proof requires quantum computation. However, previous PoQW proposals lacked two important features. First, verification should use a public classical algorithm, allowing anyone to verify a proof. Second, capturing the notion of "quantum work" requires a lower bound on the amount of quantum computation needed to produce a proof. We give two PoQW constructions with deterministic public classical verification in the quantum random-oracle model (QROM). Both are built on the Yamakawa-Zhandry relation (FOCS 2022), which is a puzzle that admits an efficient quantum algorithm but is hard for classical algorithms. In the first construction, mining requires a quantum computer, but most of the "work" can nevertheless be done through a classical search. The second PoQW ensures that the work done in mining is quantum. We prove that any successful miner must make a number of quantum oracle queries that grows with the difficulty of the puzzle, even with polynomially many classical queries. Verification remains classically efficient, but its cost grows with the difficulty. Using Fiat-Shamir sampling and Merkle trees, we improve efficiency by reducing both proof length and verification cost while preserving the quantum-work lower bound.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.36291) | 2026-12-23
