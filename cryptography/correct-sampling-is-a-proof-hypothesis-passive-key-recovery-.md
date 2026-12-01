---
title: "Correct Sampling Is a Proof Hypothesis: Passive Key Recovery from HAETAE"
date: "2026-11-28"
updated: "2026-12-01"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3100"
summary: "We present a passive attack on HAETAE, a lattice signature selected by the Korean post-quantum cryptography competition, and to our knowledge the first key recovery against it needing neither active i"
last_verified: "2026-12-01"
review_by: "2027-03-01"
stale: false
---

We present a passive attack on HAETAE, a lattice signature selected by the Korean post-quantum cryptography competition, and to our knowledge the first key recovery against it needing neither active interference nor physical access. Using only honest public signatures, we recover the complete secret vectors of four independently generated keys in four completed attempts: three signed by implementations built on HAETAE's KpqC Round 2 code, with HAETAE 1.1.2's interval-mass table and Bernoulli test, and one by official HAETAE 1.1.2. Recovery took about 2^{40} signatures per key at NIST level 2 and 2^{42} at level 5, at most 2^{-22} of the NIST call's 2^{64} per-key budget, each checked against its verification key. We identify a mismatch between the interval masses the Gaussian sampling table stores and the point masses its test requires, and a separate non-equivariance of the commitment quantisers. One secret coordinate is the constant 1, yielding a keyless statistic that tracks the hidden branch sign; under the defective sampler, public signatures estimate its key-direction covariance. In simulation of a simplified signing model, the sampler defect alone suffices to reproduce the observed leakage magnitude. The recoveries solve no lattice problem; what fails is the unforgeability bound's ideal sampling law, so the implemented sampler enters the security analysis.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3100) | 2026-11-28
