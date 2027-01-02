# Network latency

> **Network latency** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Network latency is the time it takes for data to travel from source to destination. It includes propagation, transmission, processing, and queuing delays. In distributed systems, latency compounds across many hops.

## Why you care (senior lens)
User experience and system throughput are bounded by latency. Tail latency (p99) drives retries, timeouts, and cascading failures. Senior engineers budget latency per hop and design to reduce round trips.

## How it works, step by step
1. Propagation delay: distance/signal speed (physics).
2. Transmission delay: packet size / link bandwidth.
3. Processing delay: routers/NICs/proxies/services handling packets.
4. Queuing delay: waiting in buffers under congestion (often dominant).
5. RTT = time for request+response round trip; many protocols need multiple RTTs (TCP+TLS).
6. Tail latency amplifies in fan-out systems (99th percentile per dependency).

## Picture the flow
```text
User -> CDN 20ms -> LB 2ms -> app 5ms -> DB 10ms = 37ms base
+ queueing under load +30ms
+ cross-region extra +80ms
Fan-out to 10 services: probability of hitting one slow tail rises sharply
```

## A concrete example
A checkout call fans out to 5 services serially, each 20ms p50 but 200ms p99. End-to-end p99 becomes terrible. Fix: parallelize independent calls, add timeouts, cache, colocate chatty services, and use hedged requests carefully.

## Design decisions and trade-offs
- Reduce round trips (connection reuse, batching, HTTP/2).
- Colocate services that chat frequently.
- Set per-hop latency budgets and SLOs.
- Use tail-tolerant techniques (hedging, deadlines) cautiously.

## Common mistakes (and how to avoid them)
- Looking only at average latency, not p95/p99.
- Serial fan-out to many dependencies.
- Cross-region chatty calls.
- Ignoring queueing under load.
- Retry storms multiplying latency.

## Production checklist
- Define SLOs/alerts for network latency signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- RTT, p50/p95/p99 end-to-end and per hop.
- Queue depth, retransmits, timeout rate.
- DNS/TCP/TLS handshake time.
- Tail latency amplification in fan-out.

## Senior-level interview answer
"Network latency is propagation plus transmission plus processing plus queuing. At senior level I manage latency budgets, minimize RTTs, avoid chatty cross-zone calls, and design for tail latency. The key equation is fan-out: one slow dependency can dominate user latency."

## Quick self-check
- Can I draw the network latency path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
