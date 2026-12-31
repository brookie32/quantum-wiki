---
title: "Rewind and Replay: Updatable and Time-Travel PIR from a Stale Hint"
date: "2026-12-31"
updated: "2026-12-31"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3717"
summary: "Rewind and Replay let a FrodoPIR or SimplePIR client keep one hint while the database changes and read any record at any recent version, revealing neither. A hint describes one database; its entry-lev"
last_verified: "2026-12-31"
review_by: "2027-03-31"
stale: false
---

Rewind and Replay let a FrodoPIR or SimplePIR client keep one hint while the database changes and read any record at any recent version, revealing neither. A hint describes one database; its entry-level patch from incremental SimplePIR costs n multiply-adds per changed cell for LWE dimension n. Leaving the hint stale, Rewind subtracts the changes from each answer, at one multiply-add per stale cell, and Replay carries the record to the requested version. Repair becomes rent-or-buy. When changed cells are charged until repaired, a break-even rule spends at most 2-1/n times the multiply-adds of the best schedule of repairs in hindsight, which no deterministic rule improves. Reading the past takes one ordinary query, and a client whose server keeps no history must distinguish the recent histories ending in the current database. On a week of Ethereum at 205 million accounts and one query a day, we count 4.4imes 10^{10} multiply-adds a day for patching against 5.5imes 10^{3} for a stale hint that corrects only the queried record's columns, files an entry per changed cell and downloads one 273 MB hint. In our open-source implementation a patch takes 4–14× the local computation time of a filed entry, the saving per changed cell.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3717) | 2026-12-31
