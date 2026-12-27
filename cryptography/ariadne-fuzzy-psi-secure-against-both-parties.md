---
title: "Ariadne: Fuzzy PSI Secure Against Both Parties"
date: "2026-12-25"
updated: "2026-12-27"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3623"
summary: "Fuzzy private set intersection (fuzzy PSI) lets a receiver learn which of its points lie close to the points of a sender, while the sender learns nothing. The parties that need it, such as banks looki"
last_verified: "2026-12-27"
review_by: "2027-03-27"
stale: false
---

Fuzzy private set intersection (fuzzy PSI) lets a receiver learn which of its points lie close to the points of a sender, while the sender learns nothing. The parties that need it, such as banks looking for transfers with nearly equal amounts and times, or agencies comparing sightings in space and time, do not trust each other and have reasons to cheat. Yet almost all fuzzy PSI protocols assume semi-honest parties, and most of them also assume that the points of one or both parties are far apart. We present Ariadne, a fuzzy PSI protocol for the L_infty distance that stays secure when either party is malicious and that accepts arbitrary inputs. The receiver learns exactly the sender's points that lie within distance elta of its own points, or within a radius that the sender chooses for each of its points. At the core of Ariadne is a committed path-bound oblivious PRF. The receiver commits to each of its points once and obtains pseudorandom values for the cells of a canonical cover that contain the point, at about one exponentiation per value. A single consistency check, whose outcome provably does not depend on the receiver's points, rules out selective failures. A malicious sender can therefore only shrink the regions on which its points match and use more points, up to O((logelta)^d) times as many as an honest sender, while a malicious receiver learns the matches of no more points than it committed to. Ariadne is secure in the random-oracle model under DDH and the (2^w-1)-power DDH assumption, where w is the number of bit positions that share a VOLE key, or under DDH alone for w=1. It uses a VOLE functionality with the key leakage of malicious VOLE, which we realize from LPN. For two sets of 2^{12} points in the plane at elta=32, Ariadne sends 23.03 MB and runs in 6.13 s on one thread, or 0.57 s on 32 threads. With 32-bit coordinates, this is 1.13imes the communication and 3.4imes the single-thread time of a recent semi-honest protocol that needs the points of each set to be more than 2elta apart (1.9imes and 4.9imes with the 64-bit coordinates of its implementation). Ariadne sends 17imes less data than expanding the sender's balls under a maliciously secure OPRF, and, in the setting where the authors of the only prior maliciously secure protocol estimate its cost, 44imes less data than that protocol.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3623) | 2026-12-25
