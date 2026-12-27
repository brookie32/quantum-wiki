---
title: "Trustworthy agents via formally specified deterministic cryptographic guardrails and audits"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3626"
summary: "We propose cryptographic certificates of validity for agentic systems, including but not limited to AI agents. A ‘cryptographic certificate of validity’ for a claim is a cryptographic proof that (intu"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

We propose cryptographic certificates of validity for agentic systems, including but not limited to AI agents. A ‘cryptographic certificate of validity’ for a claim is a cryptographic proof that (intuitively) can only be generated if that claim is true. Applying this in advance of agentic execution, this can be used to convert a logical specification of correct behaviour into a cryptographically secure deterministic guardrail on behaviour; applying this after execution can provide a compact cryptographic audit trail which can be easily checked by anyone and with the possibility of hiding some or all of the original data. The core idea is to formally specify a behavioural correctness or policy condition as a logical predicate, compile this predicate to a witness-checking problem over polynomial constraints, and use a succinct cryptographic proof system (and optionally zero-knowledge) to certify that the condition holds. Generating a certificate gives a cryptographic guarantee that the encoded behaviour was correct or the policy was correctly followed. This offers a middle ground between formal verification of source code, and cryptographic authentication. An agent’s observable behaviour — its actions — can be accompanied by a cryptographically verifiable proof that the behaviour satisfies an agreed formal policy, without requiring the verifier to trust the agent or to re-execute computation. Conversely, uncertified actions can be rejected. This replaces trust with verifiability, potentially greatly increasing the complexity of agentic systems that can be safely constructed. We outline the approach at a high level, give the core mathematical translation, relate the proposal to proof-carrying code, zkVMs, formal methods, and agent governance, and note the specification, auditing, and deployment questions that a full implementation must answer. The ideas in this paper have been implemented as a prototype which is freely available online.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3626) | 2026-12-25
