---
title: "PQ-SAE: A Hybrid Post-Quantum Handshake for WPA3-SAE"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3624"
summary: "WPA3 uses Simultaneous Authentication of Equals (SAE), a Dragonfly-based password-authenticated key exchange whose elliptic-curve operations are vulnerable to Shor’s algorithm on a sufficiently capabl"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

WPA3 uses Simultaneous Authentication of Equals (SAE), a Dragonfly-based password-authenticated key exchange whose elliptic-curve operations are vulnerable to Shor’s algorithm on a sufficiently capable quantum computer. This paper presents PQ-SAE, an experimental hybrid extension that adds Module-Lattice-Based Key-Encapsulation Mechanism (ML- KEM) to the SAE Commit exchange. The implementation combines the classical SAE secret and ML-KEM shared secret through HKDF-Extract, derives SAE key material with the existing SAE KDF, and binds a hash of the KEM transcript into Confirm verification. We implemented PQ-SAE in hostapd and wpa_supplicant with liboqs, evaluating ML-KEM-512, ML-KEM-768, and ML-KEM-1024. KEM payloads are carried as raw length-prefixed fields in the Authentication frame body rather than a conventional Information Element, whose one-octet length field limits its payload to 255 bytes. Using Linux mac80211_hwsim, we evaluate frame sizes, key agreement, latency, access-point processing, and malformed-input handling. All 20 correctness trials (five per configuration, including all three ML-KEM levels and classical SAE) completed over an unmodified Linux kernel; the largest observed Commit was 1698 bytes. Across 20 wire observations per configuration, mean authentication-to-association latency increased from 3.43 ms for classical SAE to 4.73 ms for ML-KEM-1024, while four-way EAPOL completion increased from 5.49 ms to 6.74 ms. These latency runs used verbose logging, so the measured increase may include unquantified logging overhead. The results characterize this software path, not commercial wireless performance. Capability negotiation, downgrade protection, and formal security analysis of the hybrid key combiner remain open problems.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3624) | 2026-12-25
