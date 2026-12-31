---
title: "Preimage Attacks on Round-Reduced Ascon: Up to 6-Round Ascon-XOF128 and 7-Round Ascon-Hash256"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3705"
summary: "We present new preimage attacks on NIST SP 800-232 Ascon-XOF128 and Ascon-Hash256 (with generic bounds of 2^{128} and 2^{192}); all Ascon-XOF128 results apply directly to Ascon-CXOF128 for any fixed c"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

We present new preimage attacks on NIST SP 800-232 Ascon-XOF128 and Ascon-Hash256 (with generic bounds of 2^{128} and 2^{192}); all Ascon-XOF128 results apply directly to Ascon-CXOF128 for any fixed customization string. Prior attacks stopped at 4 rounds on padded Ascon-XOF128 and 5 rounds on Ascon-Hash256 (with 2^{190} states of memory). In particular, algebraic methods relied on the single-word affine Round 0 of Ascon-XOF128, whereas on Ascon-Hash256 prior work did not exploit the free capacity to bypass Round 0 under the fixed first-word constraint. For Ascon-Hash256, inverting the Round-0 S-box layer partitions valid states into disjoint subspaces where a full 64-bit word varies freely after Round 0, keeping Round 1 affine while preserving the fixed first word. Skipping one nonlinear round puts (r+1)-round Ascon-Hash256 in the same algebraic setting as r-round Ascon-XOF128. On this common setting, we develop two attack families. In O(1) memory, full-state linearization with expanded S-box approximations and exact-budget SAT modeling improves 3-4 round Ascon-XOF128 and 3-5 round Ascon-Hash256, eliminating the 2^{190}-state memory at 5 rounds. Where full-state linearization runs out of degrees of freedom, partial linearization with differential filtering reaches one round further, giving the first zero-memory attacks on padded 5-round Ascon-XOF128 (2^{127.63}) and 6-round Ascon-Hash256 (2^{191.65}). With memory, we restrict active input bits to lower the output algebraic degree and apply low-memory polynomial interpolation. The resulting attacks improve 4-5 round Ascon-XOF128 and 5-6 round Ascon-Hash256 at modest memory, and reach 6 rounds on padded Ascon-XOF128 (2^{127.03} time, 2^{61.7} B). On Ascon-Hash256, varying a second word in this Round-0 partition lowers the relative degree further and yields the first 7-round attack (2^{187.33} time, 2^{115.4} B). All constructions and concrete partial-target preimages are verified against NIST SP 800-232 reference code.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3705) | 2026-12-30
