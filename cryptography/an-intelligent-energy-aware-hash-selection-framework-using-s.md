---
title: "An Intelligent Energy-Aware Hash Selection Framework Using SHA-256 and Ascon-Hash256 for Resource-Constrained IoT Devices"
date: "2026-12-22"
updated: "2026-12-22"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3531"
summary: "Everyday IoT devices use hash functions to authenticate software updates, protect sensor measurements from being changed, and ensure security of wireless communications. However, small IoT edge device"
last_verified: "2026-12-22"
review_by: "2027-03-22"
stale: false
---

Everyday IoT devices use hash functions to authenticate software updates, protect sensor measurements from being changed, and ensure security of wireless communications. However, small IoT edge devices have tight constraints due to the usage of coin cells or solar energy harvesting, variable message lengths, and short processing deadlines. Having only one hash algorithm makes the choice of hash function inconvenient because the SHA-256 performs very fast at the expense of energy consumption when working with long messages on a 32-bit processor and its hardware engine, while the NIST lightweight hash function Ascon-Hash256 consumes orders of magnitude fewer resources when operating on small sensor messages. In this paper, we introduce AdaptiveHash - a lightweight and energy-aware runtime framework to select the most efficient hash function for each particular message. The selection is made based on the following four real-time metrics of a device: residual battery power, message length, processor queue occupancy, and security requirement. The framework uses an integer-based selection rule. Our experiment shows the significant performance gain for real ARM Cortex-M0+ and Cortex-M4 microcontrollers under real sensor loads with energy savings up to 28.4% and reduced worstcase latency by 19.7%

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3531) | 2026-12-22
