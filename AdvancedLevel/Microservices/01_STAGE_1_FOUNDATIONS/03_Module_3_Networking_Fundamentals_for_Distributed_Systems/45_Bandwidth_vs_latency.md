# Bandwidth vs latency

> **Bandwidth vs latency** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Bandwidth is how much data you can send per second (capacity, like number of highway lanes); latency is how long one bit takes to arrive (delay, like travel time). A fat pipe can still be slow if the RTT is high.

## Why you care
Confusing the two leads to wrong fixes: a 10 Gbps link across regions still feels slow for chatty RPCs because each round-trip costs ~100 ms. Throughput is bound by `window / RTT` (bandwidth-delay product), not just bandwidth.

## How it works, step by step
1. **Bandwidth** (bps): link capacity; increased by bigger pipes or more links.
2. **Latency** (ms): propagation (distance/speed of light) + transmission + queueing + processing.
3. **Bandwidth-delay product (BDP)** = bandwidth × RTT = data in flight needed to fill the pipe.
4. To saturate a 10 Gbps link at 100 ms RTT you need ~125 MB in flight — requiring large TCP windows (window scaling) or parallel streams.
5. Reduce latency with locality/caching; increase throughput with parallelism, bigger windows, or compression.

## Picture the flow
```text
throughput <= min(bandwidth, congestion_window / RTT)
BDP = 10 Gbps * 100 ms = 125 MB in flight to fill the pipe
```

## A concrete example
Moving 1 TB between continents over a 10 Gbps link takes ~800 s minimum (bandwidth-bound), but a single sequential 1 MB RPC with 150 ms RTT delivers only ~6.6 MB/s (latency-bound).

## Common mistakes
- Adding bandwidth to fix latency-bound chatty workloads (no improvement).
- Disabling TCP window scaling on long-fat networks, capping throughput far below link capacity.
- Ignoring propagation delay: light in fiber is ~200,000 km/s, so cross-region RTT has a physical floor.

## What to watch (metrics)
- RTT, throughput, BDP vs actual `cwnd`, link utilization, window-scaling support.

## 30-second interview answer
"Bandwidth is capacity; latency is delay per trip. Throughput is limited by both — roughly `cwnd / RTT` — so high-BDP links need large windows to fill, while chatty RPCs are latency-bound regardless of bandwidth. Fix latency with locality and caching, throughput with parallelism."
