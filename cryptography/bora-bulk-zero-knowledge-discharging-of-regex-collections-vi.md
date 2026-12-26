---
title: "BORA: Bulk Zero-Knowledge Discharging of Regex Collections via Tiered Approximation (Extended Version)"
date: "2026-12-25"
updated: "2026-12-26"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3622"
summary: "Regex non-match is a core primitive in malware scanning, genome screening, and compliance auditing. Proving in zero knowledge that a committed document matches no pattern in a ruleset protects privacy"
last_verified: "2026-12-26"
review_by: "2027-03-26"
stale: false
---

Regex non-match is a core primitive in malware scanning, genome screening, and compliance auditing. Proving in zero knowledge that a committed document matches no pattern in a ruleset protects privacy, but existing full-regex provers rescan the document once per rule and do not scale. We present BORA, the first zero-knowledge prover to clear gigabyte-scale corpora against an industrial-scale regex rule- set in a single amortized pass. At its heart is the cascade, a tiered over-approximation discharging most (rule, docu- ment) pairs at its cheapest tier, with no false negatives by construction. Two mechanisms scale the cascade. A ruleset- independent relational encoding compiles regex predicates into projections and joins over lookup arguments. FOLDPOT, a folding framework combining non-uniform folding, commit- and-fold, and distributed lookups, keeps each tier’s cost low. We evaluate BORA on malware, genome, and compli- ance workloads. It certifies all CentOS executables malware- free against 38,875 of CLAMAV’s 38,889 logical signatures with PCRE support in under 20 hours end to end, producing constant-size proofs.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3622) | 2026-12-25
