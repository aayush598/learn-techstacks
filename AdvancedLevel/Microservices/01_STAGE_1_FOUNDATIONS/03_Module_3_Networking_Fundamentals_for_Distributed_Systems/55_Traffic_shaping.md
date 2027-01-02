# Traffic shaping

> **Traffic shaping** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Traffic shaping controls traffic rate/flow to smooth bursts and enforce bandwidth policies. It uses queues, priorities, and rate limits to protect critical traffic.

## Why you care (senior lens)
In shared networks, unshaped bulk jobs can starve latency-sensitive APIs. Shaping creates predictable performance under contention.

## How it works, step by step
1. Classify traffic (critical API, batch, backup, realtime).
2. Assign queues/priorities and bandwidth limits.
3. Apply shaping/policing at egress/ingress points.
4. Drop/mark/delay excess low-priority traffic.
5. Monitor queue latency and fairness.

## Picture the flow
```mermaid
flowchart TD
  Nd072ff4922["10Gbps link shared:"]
  N86d7406fb7["- API traffic: priority high, min 4Gbps"]
  N262cb062e1["- Replication: medium"]
  N6c5632619a["- Backup: low, capped at 2Gbps, delayed during peak"]
  Ne0d1895cd6["Result: API p99 stable during backup window"]
  Nd072ff4922 --> N86d7406fb7
  N86d7406fb7 --> N262cb062e1
  N262cb062e1 --> N6c5632619a
  N6c5632619a --> Ne0d1895cd6
```

## A concrete example
Nightly backups saturated NIC and hurt checkout latency. Traffic shaping capped backup bandwidth and gave priority to API traffic. Backups took longer but customer latency stayed within SLO.

## Design decisions and trade-offs
- Prioritize user-facing critical traffic.
- Cap bulk/background jobs.
- Use shaping with backpressure in apps.
- Test under peak mixed workloads.

## Common mistakes (and how to avoid them)
- Single FIFO queue for all traffic.
- Policing too aggressively causing drops.
- No visibility into queueing delay.
- Shaping only at one hop while bottleneck is elsewhere.

## Production checklist
- Define SLOs/alerts for traffic shaping signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Queue depth/latency per class.
- Drops/marks by class.
- Bandwidth by traffic class.
- API p99 during background jobs.

## Senior-level interview answer
"Traffic shaping allocates bandwidth and priority across traffic classes. I protect latency-critical paths from bulk jobs using queues and caps. Senior engineers design shaping end-to-end and verify with mixed-load tests."

## Quick self-check
- Can I draw the traffic shaping path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
