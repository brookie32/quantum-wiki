---
title: "Compressing UOV/MAYO Public Keys for Free"
date: "2026-11-27"
updated: "2026-11-29"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3081"
summary: "UOV, MAYO, and QR-UOV are multivariate signature schemes in the third round of NIST's call for additional post-quantum signatures. They have short signatures and fast signing and verification, but rel"
last_verified: "2026-11-29"
review_by: "2027-02-27"
stale: false
---

UOV, MAYO, and QR-UOV are multivariate signature schemes in the third round of NIST's call for additional post-quantum signatures. They have short signatures and fast signing and verification, but relatively large public keys. We show how to make these public keys smaller, essentially for free. A public key consists of a short seed, from which most of the public map is expanded, and one block mathbf{P}^{(3)} that is computed from the secret key and stored explicitly. We observe that the key generator can efficiently choose the secret key such that part of mathbf{P}^{(3)} also equals pseudorandom values expanded from the seed, so that this part no longer needs to be stored. We prove that the modification does not weaken the security of the schemes. The public keys shrink by 14-19% for MAYO (e.g., from 1456 to 1176 bytes for MAYO_1), by 5.2-21.4% for QR-UOV, and by 3.4-6.9% for UOV. Signing and verification are unchanged.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3081) | 2026-11-27
