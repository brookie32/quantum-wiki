---
title: "PRF Security of Feedback-Mode Key Derivation Functions"
date: "2026-12-20"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3488"
summary: "NIST SP 800-108r1 specifies key derivation functions (KDFs) based on pseudorandom functions (PRFs). In ePrint 2025/1586, Bhaumik et al. identified an efficient distinguishing attack against an instanc"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

NIST SP 800-108r1 specifies key derivation functions (KDFs) based on pseudorandom functions (PRFs). In ePrint 2025/1586, Bhaumik et al. identified an efficient distinguishing attack against an instance of the feedback-mode KDF and proposed four countermeasures. In this paper, we formally establish the PRF security of the four resulting constructions. Our security bounds characterize the effects of the initial-value length, the size of the initial-value space, the derivation of the initial value from the input, and the use of a block counter. We also investigate the role of input encoding in the security of feedback-mode KDFs. In particular, we show that changing the length of the initial value alone does not necessarily prevent slide attacks when simple concatenation is used to encode PRF inputs. This observation illustrates the importance of the unambiguous input encoding required by NIST SP 800-108r1.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3488) | 2026-12-20
