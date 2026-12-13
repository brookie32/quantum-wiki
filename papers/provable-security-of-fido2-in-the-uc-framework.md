---
title: "Provable Security of FIDO2 in the UC Framework"
date: "2026-12-12"
updated: "2026-12-13"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3337"
summary: "FIDO2 is a widely deployed authentication protocol and has become the de facto standard for modern authentication. It is composed of two sub-protocols, namely CTAP 2.1 and WebAuthn 2. Up to now, only "
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

FIDO2 is a widely deployed authentication protocol and has become the de facto standard for modern authentication. It is composed of two sub-protocols, namely CTAP 2.1 and WebAuthn 2. Up to now, only game-based security notions are considered for CTAP 2.1, WebAuthn 2, and FIDO2. We setup universal composable (UC) frameworks for CTAP 2.1, WebAuthn 2, and FIDO2 by defining their ideal functionalities. We prove that their UC security implies the corresponding game-based security, and hence is a stronger notion. Moreover, we prove UC security for WebAuthn 2. As for CTAP 2.1, we prove that its UC security is only against restricted adversaries who are not allowed to implement active attacks in the binding phase. Accordingly, FIDO2 achieves UC security only against restricted adversaries as well. To lift the restriction, we upgrade CTAP 2.1 to CTAP 2.1* by replacing the binding phase with a UC-secure password-authenticated key exchange (PAKE) protocol, and prove that CTAP 2.1* achieves UC security. Replacing CTAP 2.1 with CTAP 2.1* in FIDO2 results in a new FIDO2* protocol, which achieves UC security with the help of the UC composition theorem.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3337) | 2026-12-12
