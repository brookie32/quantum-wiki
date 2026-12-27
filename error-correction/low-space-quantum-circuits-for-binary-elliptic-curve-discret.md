---
title: "Low-Space Quantum Circuits for Binary Elliptic-Curve Discrete Logarithms"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "error-correction"
tags: [error-correction, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3634"
summary: "Solving the elliptic-curve discrete logarithm problem (ECDLP) with Shor's algorithm is a central benchmark of quantum cryptanalysis, where logical qubit width is a key early hardware bottleneck. Over "
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

Solving the elliptic-curve discrete logarithm problem (ECDLP) with Shor's algorithm is a central benchmark of quantum cryptanalysis, where logical qubit width is a key early hardware bottleneck. Over binary elliptic curves (F_{2^n}), we focus on lowering the logical workspace of end-to-end circuits based on Fermat/Itoh--Tsujii inversion, which have previously remained wide. We develop a general low-space architecture that executes Itoh--Tsujii arithmetic directly inside 5n and 4n workspaces for ordinary binary curves over odd-degree n. First, replacing three-register ancilla-free Karatsuba multipliers (van Hoof; Banegas et al.) on Frobenius doublings xmapsto x^{2^k+1}, we construct a new ancilla-free two-register multiplier that preserves Karatsuba Toffoli efficiency and uses a multiplicative twist to guarantee a uniform seven-block realization for odd nge 5. Second, applying X-basis measurement-based uncomputation and spooky pebbling (Gidney; Kornerup et al.) to affine point addition, we reclaim the slope register right after the midpoint update and cancel its quadratic phase via Toffoli-free Clifford gates once the second inverse is ready, without rebuilding the slope. Third, for Itoh--Tsujii inversion inside two-slot (4n) point addition, we derive a closed-form optimal multiplication count for any feasible chain under our measurement-aware model and prove binary-chain optimality among ordinary addition chains. On NIST~B-233 with measurement-free lookups, our circuits require 1{,}177 qubits at full quantum phase estimation (QPE) precision and 1{,}178 (5n) or 945 (4n) qubits under shortened QPE with ideal rotations and bounded classical postprocessing---reducing logical width by 18.0%--34.2% below Kim and Hong (1{,}437 qubits) and by 61.2%--68.9% below Garn and Kan (3{,}036 qubits). In Toffoli count, these circuits use 11.81ext{M} Toffolis at full precision and 10.82ext{M} (5n) or 16.20ext{M} (4n) under shortened QPE, trading higher gate counts than Garn and Kan (4.42ext{M} without and 3.65ext{M} with 48-bit precomputation) for substantially narrower width

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3634) | 2026-12-25
