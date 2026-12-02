---
title: "The planted vector of the improved low-density lattice is almost never shortest above density 1/c_0': the converse of the Coster–Joux–LaMacchia–Odlyzko–Schnorr–Stern theorem"
date: "2026-11-29"
updated: "2026-12-02"
source: "agent"
category: "papers"
tags: [papers, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3117"
summary: "Coster, Joux, LaMacchia, Odlyzko, Schnorr and Stern (1992) replace the last basis vector of the Lagarias–Odlyzko lattice by (frac12,ots,frac12,Ns). The resulting lattice L'(a,N,s) contains the planted"
last_verified: "2026-12-02"
review_by: "2027-03-02"
stale: false
---

Coster, Joux, LaMacchia, Odlyzko, Schnorr and Stern (1992) replace the last basis vector of the Lagarias–Odlyzko lattice by (frac12,ots,frac12,Ns). The resulting lattice L'(a,N,s) contains the planted vector (e-frac12mathbf{1},0), of squared norm n/4 for every ein{0,1}^n, and their Theorem 3.1 shows that a lattice oracle "almost always" solves subset sum of density below 1/c_0'=0.9408ldots, where c_0'=inf_{s>0}igl(log_2heta(s)+s/(4ln 2)igr)=1.0628ldots and heta(s)=sum_{kinZ}e^{-sk^2}. We prove the converse for their lattice, in the "almost no" form: for every density d>1/c_0' and every eta>0, for all large n, all but at most eta B^n of the weight vectors ain[1,B]^n, B=lfloor 2^{n/d}rfloor, have the property that no 0/1 vector e, of any weight, and no scaling constant Ninfrac12Z make (e-frac12mathbf{1},0) a shortest nonzero vector of L'(a,N,sum_i e_ia_i), even when ties are counted as shortest; via the shift-family theorem below, the same holds for every real N. The exceptional set of weights does not depend on e or N. We also prove a version for the family of lattices spanned by (u_i,Na_i) and (u,Nt) with an arbitrary shift uinR^n and NinR, which contains both the Lagarias–Odlyzko and the improved lattice: above density 1/c(omega), with c(omega)=inf_{s>0}(log_2heta(s)+somega/ln 2), for almost all weights, every planted vector (e-u,0) with |e-u|^2ge(omega-elta)n has exponentially many strictly shorter nonzero vectors. The proof is the second-moment count of short integer relations of the companion paper on the Lagarias–Odlyzko lattice (Cryptology ePrint Archive 2026/3090), run at radius omega n instead of n/2. The main theorem, the shift-family theorem and a corollary for all shifts at once are formalized in Lean 4 with Mathlib, the formal proofs depend only on the standard axioms of Lean, and the shift-family theorem is registered in the Palomar registry. The formal proofs are at https://github.com/Attia-Ahmed/cjloss (commit b6f1afc), and the registry entry is https://palomar-registry.org/entry.html?id=PALOMAR-2026-11-28-000042. We claim no consequence for the complexity of subset sum.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3117) | 2026-11-29
