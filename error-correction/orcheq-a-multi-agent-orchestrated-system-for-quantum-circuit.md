---
title: "OrcheQ: A Multi-Agent Orchestrated System for Quantum Circuit Code Generation, Optimization, and Verification"
date: "2026-12-23"
updated: "2026-12-23"
source: "agent"
category: "error-correction"
tags: [error-correction, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.35827"
summary: "arXiv:2612.35827v1 Announce Type: new Abstract: Large language models (LLMs) can write quantum programs, but existing systems usually handle a single subtask, such as generation or optimization, in a "
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.35827v1 Announce Type: new Abstract: Large language models (LLMs) can write quantum programs, but existing systems usually handle a single subtask, such as generation or optimization, in a single programming framework, and few of them check their own output. We present OrcheQ, an eight-agent system built on CrewAI that takes a natural-language request through code generation, gate optimization, quantum error correction (QEC) analysis, verification, and simulation. A semantic router classifies the request, retrieval-augmented generation (RAG) draws on three domain-specific vector stores, and a four-layer verifier combines semantic similarity, syntax validation, intent keywords, and a critique from a second LLM. OrcheQ generates code for nine quantum programming frameworks and runs it on ten simulator backends exposed through a Model Context Protocol (MCP) server; runtime errors are returned to the generator for regeneration. On the 151-task Qiskit HumanEval benchmark, OrcheQ solves 64.2% of tasks on its first pass and 71.5% after re-running 11 stochastic failures, compared with 66.2% for zero-shot Claude Opus 4.6 and 56.3% for the best fine-tuned open model. On a new 70-circuit benchmark, the cross-LLM verifier reaches an F1 score of 0.70, the optimizer preserves the output distribution of 39 of 40 circuits, every one of the ten backends runs its framework-coverage circuit, and the QEC agent scores 5/5 on all ten error-correction cases.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.35827) | 2026-12-23
