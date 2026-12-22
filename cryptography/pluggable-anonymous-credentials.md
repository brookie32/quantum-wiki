---
title: "Pluggable Anonymous Credentials"
date: "2026-12-19"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3479"
summary: "Anonymous credentials (and other privacy-enhanced authentication methods like group signatures) allow users to create assertions about their attributes and authorizations. As full anonymity is usually"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Anonymous credentials (and other privacy-enhanced authentication methods like group signatures) allow users to create assertions about their attributes and authorizations. As full anonymity is usually undesirable, there exists a cottage industry of academic extensions to the basic anonymous credential system of proving ownership of a signature on the user attributes in zero-knowledge, each extension providing a slightly different feature, e.g., different pseudonym, revocation, or attribute disclosure mechanisms. In this work, we define a truly modular anonymous credential framework inspired by the simulation paradigm that allows for fine-tuning the utility-vs-privacy tradeoff. We define two layers of abstraction: a core layer that establishes the basic functionality, and a plugin layer that can tailor the system to specific use-cases. By keeping track of inter-plugin dependencies and plugin-specific leakage, we enable a natural plug-and-play and composable vision for Pluggable Anonymous Credentials (PACs).

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3479) | 2026-12-19
