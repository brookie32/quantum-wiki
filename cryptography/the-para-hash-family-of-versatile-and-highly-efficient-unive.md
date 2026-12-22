---
title: "The Para-Hash Family of Versatile and Highly Efficient Universal Hash Functions"
date: "2026-12-20"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3492"
summary: "In 2023, Ghosh et al. proposed Multimixer, a family of block-parallelizable universal hash functions. It follows the Key-then-Hash paradigm, where independent blocks of the secret key are added to the"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

In 2023, Ghosh et al. proposed Multimixer, a family of block-parallelizable universal hash functions. It follows the Key-then-Hash paradigm, where independent blocks of the secret key are added to the input before each resulting block is processed with the same universal hash function, and the results are summed. Using efficient additions, multiplications, and ANDs, Multimixer could offer acceptable bounds of 2^{-128} or less for almost-uniformity and almost-universality, at attractive performance on platforms without dedicated aes instructions such as microcontrollers. However, its performance was less competitive on platforms with native AES instructions, which does not address the increasing distribution of AES native instructions to more and more mobile devices. Moreover, the output size of its public block function of Multimixer doubles that of the input, rendering any finalization more complicated than for hash functions whose co-domain matches the domain. In this work, we introduce Para-Hash, which follows the Key-then-Hash paradigm, but combines the use of two-round AES with cross multiplications for targeting a wide range of platforms where AES rounds are on par with or more efficient than integer multiplications. We propose two versions, a primary recommendation Para-Hash-v1 and a secondary recommendation Para-Hash-v2, using multiplications over a finite field and the integers, respectively. The former can benefit from efficient multiplication instructions, which are available in most desktop and server architectures, while the latter can use standard multiplications. Para-Hash exploits the advantages of hardware support for the AES round function and the good diffusion properties of two-round AES. We show that name is close to 2^{-128}-almost-XOR-universal and equip our proposals with implementation results on multiple current platforms. Para-Hash-v1 exhibits high and consistent performance on all tested platforms, outperforming well-known existing designs such as Multimixer-128 and NH on most platforms, and is often on par with the purely AES-based EliHash.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3492) | 2026-12-20
