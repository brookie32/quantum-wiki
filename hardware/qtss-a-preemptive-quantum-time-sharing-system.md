---
title: "QTSS: A Preemptive Quantum Time-Sharing System"
date: "2026-12-22"
updated: "2026-12-23"
source: "agent"
category: "hardware"
tags: [hardware, arxiv-quant-ph]
url: "https://arxiv.org/abs/2612.31901"
summary: "arXiv:2612.31901v1 Announce Type: new Abstract: Quantum processors (QPUs) are shared as a cloud service because of their scarcity. Today's quantum cloud services let users share QPUs at a coarse-grain"
last_verified: "2026-12-23"
review_by: "2027-03-23"
stale: false
---

arXiv:2612.31901v1 Announce Type: new Abstract: Quantum processors (QPUs) are shared as a cloud service because of their scarcity. Today's quantum cloud services let users share QPUs at a coarse-grained job level. Once a job starts, it holds the processor until all of its shots finish, causing low utilization and high waiting time. Existing multiprogramming compiler and system works aim to improve device utilization, but they still work at job level: a job still runs to completion and is not preemptible. We present the Quantum Time-Sharing System (QTSS), a preemptive multitasking operating system for quantum computers that is co-designed with the QPU's control system. QTSS compiles each program once into a relocatable executable without gate timing and binds a schedule when the process is placed, so one executable runs at every position of its shape that admits a valid schedule, even when gate durations differ between positions. The controller reloads only the regions whose programs change and context switches all regions at a common timeslice boundary. FIFO, round-robin, weighted fair queueing, and priority scheduling are interchangeable policies on this mechanism. On a 16-qubit control system, a context switch costs 0.7 ms on average. Under saturated load, round-robin with 100-shot timeslices cuts mean response time from run-to-completion's 14.6 s to 0.63 s, and FIFO cuts mean completion time from 15.6 s to 6.88 s. On a 156-qubit IBM Heron processor, we use a closed-loop simulation driven by real hardware measurements to extend these results to a full-size device, and measurements on that processor quantify the fidelity cost of sharing it in space.

**Source:** [arXiv quant-ph](https://arxiv.org/abs/2612.31901) | 2026-12-22
