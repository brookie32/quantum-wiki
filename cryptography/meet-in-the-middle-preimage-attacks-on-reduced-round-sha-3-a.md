---
title: "Meet-in-the-Middle Preimage Attacks on Reduced-Round SHA-3 and Xoodyak"
date: "2026-12-30"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3702"
summary: "Following Qin et al.'s meet-in-the-middle (MitM) preimage framework for sponge functions (EUROCRYPT 2023) and its separation of linear and nonlinear bit cancellations (ToSC 2025), prior applications t"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Following Qin et al.'s meet-in-the-middle (MitM) preimage framework for sponge functions (EUROCRYPT 2023) and its separation of linear and nonlinear bit cancellations (ToSC 2025), prior applications to hi-based sponge functions have been limited to 4 rounds on full-width Keccak/SHA3-384 and SHA3-512, and to 3 rounds on Xoodyak-XOF. In this paper, targeting full 1600-bit SHA-3 with standard padding as well as 384-bit Xoodyak-XOF, we present the first 5-round MitM preimage attacks on SHA3-384 and SHA3-512, the first 4-round MitM preimage attack on Xoodyak-XOF, the first MitM preimage attack on SHA3-256 under this framework (reaching 4 rounds), faster 4-round trade-offs for SHA3-384 and SHA3-512, and a lower-memory 3-round attack on Xoodyak-XOF. Our constructions rely on two algebraic refinements. First, by refining the bit-level state encoding to distinguish fixed 0/1 constants from unfixed gray bits and track linearity on both neutral sets, we use fixed constants to suppress red-blue diffusion in the early rounds and exploit affine preservation across hi to enable linear cancellations over the first two rounds. Second, we unify target-dependent last-round partial matching across both permutations, notably introducing a 6-bit quadratic matching method on the sixth digest lane of SHA3-384 (combining probabilistic blue-side filtering with final-round red nonlinear cancellations), applying the same final-round red nonlinear cancellation mechanism to the 3-bit hi columns of Xoodyak-XOF, and using projected partial-hi linear matching for SHA3-256. In total, we obtain nine two-block preimage attacks offering different time-memory trade-offs, reported as pairs (T, M) in r-round permutation calls and lookup-table entries. On 5-round SHA-3, we achieve (2^{377}, 2^{330}) and (2^{382}, 2^{232}) on SHA3-384, and (2^{509}, 2^{509}) and (2^{510}, 2^{492}) on SHA3-512. On 4-round SHA-3, we reach (2^{359}, 2^{300}) on SHA3-384 and (2^{496}, 2^{366}) on SHA3-512 (improving prior 2^{367} and 2^{500} MitM times with larger tables), as well as (2^{248}, 2^{216}) on SHA3-256. On Xoodyak-XOF, we achieve (2^{127}, 2^{90}) at 4 rounds and (2^{121}, 2^{38}) at 3 rounds (reducing prior 2^{59} un-triangulated memory at the same time). We further apply triangulating MitM (CRYPTO 2025) as post-processing to reduce peak table memory by factors of 2^{4} to 2^{56} without changing T (shown in parentheses in the tables, reaching 2^{70} for 4-round and 2^{31} for 3-round Xoodyak-XOF, improving prior 2^{37} triangulated 3-round memory). This preview focuses on the algebraic modeling, last-round partial matching, and the resulting constructions; the automated search framework will appear in the full version.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3702) | 2026-12-30
