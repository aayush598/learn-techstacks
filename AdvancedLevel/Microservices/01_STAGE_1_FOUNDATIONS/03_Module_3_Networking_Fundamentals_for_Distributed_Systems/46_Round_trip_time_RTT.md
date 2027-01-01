# Round trip time RTT

> **Round trip time RTT** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Round-trip time (RTT) is how long it takes a packet to travel from sender to receiver and the acknowledgement to come back. It is the fundamental unit of network delay for interactive systems.

## Why you care
Every handshake, synchronous RPC, and lock acquisition costs at least one RTT. RTT sets the floor for tail latency and shapes TCP timeouts, congestion control, and where you place services and data.

## How it works, step by step
1. Sender stamps a timestamp/sequence number and sends a packet.
2. Receiver processes and sends an ACK.
3. Sender measures `t_ack - t_send` = RTT (smoothed into SRTT with variance RTTVAR).
4. TCP derives `RTO = SRTT + 4×RTTVAR` from these measurements.
5. RTT breaks into propagation, transmission, queueing, and processing delays.

## Picture the flow
```text
t0: send ----> receiver ----> ACK
t1: receive ACK      RTT = t1 - t0
   (one RTT for TCP handshake, +1 for TLS 1.2, ~1 for TLS 1.3)
```

## A concrete example
An API in `us-east` calling a database in `eu-west` pays ~80–100 ms RTT per round-trip; ten sequential chatty queries cost ~1 second before any real work.

## Common mistakes
- Ignoring RTT when designing chatty protocols (prefer batching/pipelining/async).
- Setting fixed timeouts instead of RTT-aware ones.
- Assuming cross-region RTT can be optimized beyond the speed-of-light floor.

## What to watch (metrics)
- RTT p50/p95/p99 between zones and regions, RTTVAR/jitter, handshake time.

## 30-second interview answer
"RTT is the time for a packet and its ACK to make a full trip; it floors latency for every synchronous call and drives TCP's RTO. I use locality, batching, pipelining, and caching to avoid paying RTT repeatedly."
