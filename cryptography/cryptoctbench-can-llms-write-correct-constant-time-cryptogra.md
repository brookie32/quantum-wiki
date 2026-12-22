---
title: "CryptoCTBench: Can LLMs Write Correct, Constant-Time Cryptography? Evidence from ML-KEM and Ascon"
date: "2026-12-20"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3486"
summary: "Large language models now generate cryptographic code, and NIST has standardized the post-quantum ML-KEM as FIPS 203 and the lightweight Ascon as SP 800-232, replacing the round-three Kyber and Ascon "
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Large language models now generate cryptographic code, and NIST has standardized the post-quantum ML-KEM as FIPS 203 and the lightweight Ascon as SP 800-232, replacing the round-three Kyber and Ascon v1.2 submissions. With CryptoCTBench, a benchmark for LLM-generated implementations of both standards, we ask whether models implement the superseded versions, whether their correct code is constant-time on the processors it targets, whether prompting helps, and whether a passing self-test can hide a broken cipher. In short, the flagship models mostly write correct code, but correct is not the same as constant-time. We collected 780 generations of C code for Ascon-AEAD128 and ML-KEM-768 from 13 model entries under 3 prompt conditions, tested them against pinned vectors of both versions and for silent breakage, and checked the correct ones for divides on secret data per target, Valgrind taint and emulated Cortex-M0 cycle counts. The flagship models, chosen before the run, passed every official vector in 17 to 20 of 20 zero-shot samples, and none of the 556 samples that built and ran consistently implemented a superseded version. On an emulated Cortex-M0, 48.8% of the correct ML-KEM samples (-Os builds) had an input-dependent cycle count, and a rule for division on secret data found a divide that the Cortex-M0 keeps even at -O2 in 46.3% of them, where gcc on x86-64 keeps 1.7%; at -Os x86-64 keeps one in 52.9%. In the models that rarely wrote correct code, a passing self-test meant little: every sample of gpt-oss-120b and GPT-4o that passed its own test fails the official vectors, and 14 of gpt-oss-120b's 18 and 13 of GPT-4o's 13 such samples carry a breakage flag. In an unplanned comparison, the security-aware prompt came with fewer correct samples: pooled over the models with a correct zero-shot sample, it gave 149 correct samples of 180 against 171 zero-shot, mostly through build failures, many of them answers cut off at the output cap, and for none of these models did its correct ML-KEM samples show an input-dependent cycle count on the emulated Cortex-M0, against 61 of 85 zero-shot. We release the harness, prompts and data as CryptoCTBench, with the generated code marked as insecure.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3486) | 2026-12-20
