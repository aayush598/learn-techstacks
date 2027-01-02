# Bandwidth

> **Bandwidth** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Bandwidth is the maximum data transfer capacity of a link or path, usually measured in bits per second. Throughput is the actual achieved rate, which is often lower due to latency, loss, congestion, and protocol limits.

## Why you care (senior lens)
Bandwidth limits affect large payloads, media, replication, backups, and east-west traffic. Underestimating bandwidth causes packet drops, slow transfers, and saturated NICs/links.

## How it works, step by step
1. Link has nominal capacity (1Gbps, 10Gbps, etc.).
2. Actual throughput limited by TCP window/RTT (BDP), congestion, loss, and app behavior.
3. Bandwidth-delay product: amount of data 'in flight' to fill pipe.
4. Congestion causes queues/drops -> retransmits -> lower goodput.
5. Compression and payload reduction improve effective throughput.

## Picture the flow
```mermaid
flowchart TD
  N98af5c522d["1 Gbps link, RTT 50ms"]
  Nf778a42d6f["BDP = 1,000,000,000 bits/s * 0.05s = 50,000,000 bits = 6.25 MB in flight"]
  Nc709c7850b["Small TCP window"]
  N7a851dc4b5["can't fill pipe"]
  Nd1d1863353["low throughput despite high bandwidth"]
  N98af5c522d --> Nf778a42d6f
  Nf778a42d6f --> Nc709c7850b
  Nc709c7850b --> N7a851dc4b5
  N7a851dc4b5 --> Nd1d1863353
```

## A concrete example
A service replicates 500 GB snapshots across regions over a 1 Gbps path with 80ms RTT. Transfer took far longer than naive calc due to TCP window and loss. Fix: tune buffers/BDP, use parallel streams, compress data, or use dedicated transfer tooling.

## Design decisions and trade-offs
- Know BDP for high-latency high-bandwidth paths.
- Use compression for compressible payloads.
- Separate bulk traffic from latency-sensitive traffic.
- Capacity plan for peak east-west and backup windows.

## Common mistakes (and how to avoid them)
- Confusing bandwidth with latency.
- Ignoring BDP for cross-region transfers.
- Bulk jobs saturating links used by prod traffic.
- No QoS/traffic shaping for mixed workloads.
- Oversized payloads (no pagination/compression).

## Production checklist
- Define SLOs/alerts for bandwidth signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Link utilization %, bytes in/out.
- Drops, retransmits, queue depth.
- TCP throughput vs expected BDP.
- NIC saturation and cost for egress bandwidth.

## Senior-level interview answer
"Bandwidth is capacity; latency is delay. High bandwidth doesn't guarantee low latency, and high latency can limit throughput (BDP). I plan for peak transfer windows, isolate bulk traffic, compress payloads, and monitor utilization/drops. Senior engineers treat bandwidth as both performance and cost constraint."

## Quick self-check
- Can I draw the bandwidth path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
