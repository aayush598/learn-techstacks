# Network congestion

> **Network congestion** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Network congestion occurs when traffic demand exceeds available path capacity or queue capacity. Buffers fill, packets delay, get dropped, or get marked (ECN), and throughput collapses if uncontrolled.

## Why you care (senior lens)
Congestion is the hidden cause behind tail latency spikes, retransmits, and cascading timeouts. Distributed systems amplify it via retries and fan-out. Senior engineers design for congestion control and backpressure.

## How it works, step by step
1. Senders inject packets faster than link/queue can drain.
2. Queues build up (bufferbloat) increasing latency.
3. When queue overflows, packets drop or ECN marks are applied.
4. TCP detects loss/ECN and reduces congestion window.
5. Retries from apps can worsen congestion (congestion collapse).
6. Load shedding, rate limiting, and backpressure stabilize system.

## Picture the flow
```text
Normal: arrival 800Mbps < 1Gbps link -> low queue
Burst: arrival 1.5Gbps > 1Gbps -> queue grows -> latency rises -> drops
TCP backs off; naive retries add more load -> collapse
Fix: rate limit + backoff + queue limits
```

## A concrete example
During a flash sale, API retries plus batch jobs saturated a shared 10Gbps uplink. p99 latency went from 30ms to 3s and TCP retransmits spiked. Fix: QoS separated bulk traffic, rate limits at edge, exponential backoff with jitter, and autoscaling consumers.

## Design decisions and trade-offs
- Use backpressure and bounded queues; avoid infinite buffers.
- Apply QoS/traffic classes for mixed workloads.
- Use exponential backoff with jitter for retries.
- Monitor queue depth and drop/ECN signals.

## Common mistakes (and how to avoid them)
- Retry storms during congestion.
- Bufferbloat (huge queues hiding loss but adding latency).
- No priority separation for critical traffic.
- Ignoring east-west traffic bursts.

## Production checklist
- Define SLOs/alerts for network congestion signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Queue depth, drops, ECN marks.
- Retransmits, RTT inflation.
- Link utilization and p99 latency.
- Retry rate and request shed count.

## Senior-level interview answer
"Congestion is demand exceeding path capacity. It shows up as queueing delay then drops. I prevent collapse with bounded queues, backpressure, jittered backoff, and traffic prioritization. Senior engineers treat retries as load multipliers and test systems under overload."

## Quick self-check
- Can I draw the network congestion path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
