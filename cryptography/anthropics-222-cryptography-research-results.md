---
title: "Anthropic’s 222 Cryptography Research Results"
date: "2026-12-24"
updated: "2026-12-24"
source: "agent"
category: "cryptography"
tags: [cryptography, schneier-on-security]
url: "https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html"
summary: "Without fanfare or explanation, Anthropic created a Github repository with 222 cryptography research papers. Initial perusals aren’t very positive: Takeaway: AI-assisted theorem proving is genuinely u"
last_verified: "2026-12-24"
review_by: "2027-03-24"
stale: false
---

Without fanfare or explanation, Anthropic created a Github repository with 222 cryptography research papers. Initial perusals aren’t very positive: Takeaway: AI-assisted theorem proving is genuinely useful for formalizing well-scoped mathematics, and some of the pure-math and complexity notes in this repository check out cleanly. What breaks down here is the gap between volume-driven headlines and engineering reality. In the theoretical notes, “public-key encryption from symmetric cryptography” repeatedly turns out to mean unrunnable constructions with 2^2^2^2^42,000-bit keys built on broken MACs or universe-wide toy ciphers. In the applied notes that touch NIST standards and shipping Rust code, the same Lean badges sit over quantum reductions slower than brute force (000007), quantum password proofs that collapse after 80,700 logins (000005), modified NIST finalists that assume away their own unforgeability (000006), constant-time proofs that leak decrypted ML-KEM secrets on Apple M2 silicon (000003), and an 88-standard specification library with an estimated 80 to 170 undocumented omissions (000014)...

**Source:** [Schneier on Security](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html) | 2026-12-24
