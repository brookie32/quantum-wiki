---
title: "New Cryptanalytic Results Against ECC"
date: "2026-12-17"
updated: "2026-12-17"
source: "agent"
category: "cryptography"
tags: [cryptography, schneier-on-security]
url: "https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html"
summary: "Eike Kiltz, a human cryptographer, just published a new cryptanalytic result against ECC. He improved on another cryptanalytic result, published by Kaiya Zhang, another human cryptographer, just a day"
last_verified: "2026-12-17"
review_by: "2027-03-17"
stale: false
---

Eike Kiltz, a human cryptographer, just published a new cryptanalytic result against ECC. He improved on another cryptanalytic result, published by Kaiya Zhang, another human cryptographer, just a day earlier. Thomas Ptacek’s comments: If this holds this is a huge result. The constant factor in Zhang’s attack from yesterday was sqrt(12), and at that bound the crossover point for this attack (where it starts beating Pollard’s rho) was impractical and past mainstream curve strength. At c=2, rather than c=sqrt(12), we’d be in “P-256 and secp256k1 are dead” terrain. But the bounds currently hide a huge constant factor that takes the attack off the table as stated...

**Source:** [Schneier on Security](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html) | 2026-12-17
