---
title: "A Simple Fallback for Public-Key Cryptography"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3336"
summary: "Public-key cryptography enables two strangers to have a private conversation in full public view, without having agreed on a secret beforehand. It secures nearly every data connection made today. But "
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Public-key cryptography enables two strangers to have a private conversation in full public view, without having agreed on a secret beforehand. It secures nearly every data connection made today. But its security rests on the computational intractability of a small set of structured mathematical problems. However, recent advances in AI-assisted cryptanalysis, together with progress towards scalable quantum computers, have shaken confidence in these assumptions and led some to question whether public-key cryptography can survive at all. In this note, we consider a world without public-key cryptography, in which symmetric encryption and authentication remain secure (cryptography where both sides already share a secret key). We revisit a proposal made by Diffie and Hellman in 1976 [DH76] (see also [LMW22]) for a simple key-agreement protocol that does not rely on any public-key assumption. We suggest using a variant of their protocol that seems reasonable given our robust and redundant modern communication infrastructure, and could be deployed rapidly, as a failsafe against a catastrophic failure of public-key cryptography. With it, a customer could establish a secret key with a bank they has never contacted, after a single trip to the supermarket.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3336) | 2026-12-12
