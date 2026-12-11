---
title: "Small Language Models for Verified OpenQASM State Preparation"
date: "2026-12-11"
updated: "2026-12-11"
source: "agent"
category: "papers"
tags: [papers, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.16559"
summary: "arXiv:2612.16559v1 Announce Type: new Abstract: We study direct generation of complete OpenQASM 2.0 programs for three families of states on two to five qubits. Three 124-million-parameter language mo"
last_verified: "2026-12-11"
review_by: "2027-03-11"
stale: false
---

arXiv:2612.16559v1 Announce Type: new Abstract: We study direct generation of complete OpenQASM 2.0 programs for three families of states on two to five qubits. Three 124-million-parameter language models, trained from random initialization, each specialize in a single family. A deterministic router admits explicitly specified requests, and a simulator checks the first generated circuit against the requested state up to global phase. The released models generated 383 correct first circuits for 384 exact-format requests across two sealed panels. The verifier withheld the sole incorrect circuit. On a public panel, the specialist and deterministic pipelines each solved all 24 cases with identical instruction counts and held six off-contract requests. In a separate paired pilot using a frozen Qwen3.5-9B normalizer and simulated review for free-form inputs, the system delivered 18/18 exact-format requests and 10/18 Gemini-assisted paraphrases under the applicable delivery policies. All ten assisted prompts that reached a specialist yielded correct first circuits. We release the checkpoints, final-continuation data, public questions, raw outputs, and runnable harness.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.16559) | 2026-12-11
