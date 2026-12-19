# A History-Based Page Migration Control Mechanism for Tiered Memory Systems

This repository contains the Linux kernel implementation for: **"A History-Based Page Migration Control Mechanism for Tiered Memory Systems"**.

It addresses **memory thrashing** and severe system overheads in CXL-based tiered memory environments under high memory pressure.

---

## Overview

Modern tiered memory systems (DRAM + CXL/NVM) rely on memory tiering to bridge the latency gap between fast and slow tiers. However, when the working set exceeds the fast tier's capacity, existing Linux kernel mechanisms (e.g., AutoNUMA, TPP) suffer from continuous, redundant memory thrashing.

This project introduces an **adaptive repromotion control mechanism** integrated into **Linux kernel 6.3**, consisting of three core components:

1. **Demotion History Tracking**
   - Tracks all demoted pages in a fixed-size global hash table (~0.05% memory overhead) using the page identifier and its **MGLRU lowest generation number** at demotion time.
   - Identifies a *recent repromotion* event on a NUMA hint fault by comparing the logical aging progress.

2. **Dynamic Thrashing Prediction (EWMA)**
   - Periodically calculates the real-time ratio of recent repromotions to total promotions.
   - Applies an **Exponentially Weighted Moving Average (EWMA)** to filter transient noise and compute a dynamic thrashing threshold.

3. **Adaptive Promotion Throttling**
   - Dynamically adjusts the data movement bandwidth between fast and slow tiers across three states (*Suppression*, *Relaxation*, and *Adaptive Adjustment*) based on the repromotion ratio vs. dynamic threshold.

---

## Key Results

| Environment | Metric | Improvement |
| :--- | :--- | :--- |
| **Small WSS (13.5GB)** | Throughput (ops/sec) | **+6.85%** vs. No Migration (19,901 vs. 18,265 ops/sec) |
| **Small WSS (13.5GB)** | p99 Tail Latency | **91µs** (Read) / **89µs** (Write) — lowest among TPP (118/115µs) and AutoNUMA (106/100µs) |
| **Medium WSS (20GB)** | Throughput (ops/sec) | **+9.57%** vs. TPP (23,406 vs. 21,360 ops/sec) |
| **Medium WSS (20GB)** | p99 Tail Latency | **-11.62%** (Read, 76 vs. 86µs) / **-12.94%** (Write, 74 vs. 85µs) vs. TPP |
| **Large WSS (27GB)** | Throughput (ops/sec) | **+6.08%** vs. TPP (24,874 vs. 23,448 ops/sec) |
| **Large WSS (27GB)** | p99 Tail Latency | **-4.68%** (Read, 61 vs. 64µs) / **-5.26%** (Write, 54 vs. 57µs) vs. TPP |
| **Dynamic Workload (27GB)** | Throughput (ops/sec) | **+3.67%** vs. TPP (17,342 vs. 16,728 ops/sec) |
| **Dynamic Workload (27GB)** | p99 Tail Latency | **-7.32%** (Read, 81.4 vs. 87.83µs) / **-8.68%** (Write, 76.4 vs. 83.66µs) vs. TPP |

---

## Testbed & Requirements

- **OS / Kernel:** Ubuntu (Linux Kernel 6.3)
- **CPU:** Dual-socket Intel Xeon Silver 4310 (Node 1 CPUs disabled to emulate a CPU-less CXL node)
- **Memory:** 16GB DDR4-2666 (Node 0, Fast Tier) + 16GB DDR4-2666 (Node 1, Slow Tier)
- **Benchmarks & Tools:** `Redis`, `YCSB`, `stress-ng`, `Intel MLC`
