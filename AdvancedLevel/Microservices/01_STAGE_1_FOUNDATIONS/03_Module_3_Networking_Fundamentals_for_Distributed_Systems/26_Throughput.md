# Throughput

> **Throughput** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Throughput is the amount of useful work completed per unit time (requests/sec, MB/s, jobs/min). It differs from bandwidth (capacity) and latency (time per request).

## Why you care (senior lens)
Systems can have low latency but poor throughput, or high throughput with bad tail latency. Senior engineers optimize for the right target based on SLOs and cost.

## How it works, step by step
1. Define unit of work (request, message, byte, transaction).
2. Measure completed work over time window.
3. Throughput limited by bottleneck resource (CPU, DB, lock, network, pool).
4. Concurrency and parallelism can raise throughput until bottleneck saturates.
5. Queueing increases latency when arrival rate nears service capacity.

## Picture the flow
```mermaid
flowchart TD
  N333ae57230["Service handles 1ms CPU per request on 4 cores"]
  N6da5594fc0["max theoretical ~4000 req/s (ideal)"]
  N8fa4853915["At 3500 req/s queues grow"]
  N91a4b39de6["latency rises"]
  Ndca6fd8530["At 4500 req/s overload"]
  Ndff984b3f5["timeouts/errors"]
  N333ae57230 --> N6da5594fc0
  N6da5594fc0 --> N8fa4853915
  N8fa4853915 --> N91a4b39de6
  N91a4b39de6 --> Ndca6fd8530
  Ndca6fd8530 --> Ndff984b3f5
```

## A concrete example
An API handled 500 rps at 20ms. After adding a slow DB lock, latency stayed 20ms at low load but throughput collapsed to 100 rps under concurrency. Fix: remove lock contention, add caching, and scale bottleneck resource.

## Design decisions and trade-offs
- Optimize bottleneck, not random component (Amdahl's Law).
- Track throughput with latency and error rate together.
- Use load tests to find saturation knee.
- Apply backpressure when over capacity.

## Common mistakes (and how to avoid them)
- Maximizing throughput while destroying p99 latency.
- Measuring input rate, not successful completed work.
- Ignoring bottleneck resource.
- No backpressure causing collapse under overload.

## Production checklist
- Define SLOs/alerts for throughput signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Successful requests/jobs per second.
- Error/timeout rate at throughput levels.
- Resource utilization at saturation point.
- Queue depth and latency as throughput rises.

## Senior-level interview answer
"Throughput is useful completed work per time. I evaluate it with latency and errors: the goal is sustainable throughput under SLO. Senior engineers find the saturation knee, protect bottlenecks, and use backpressure rather than letting overload collapse the system."

## Quick self-check
- Can I draw the throughput path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
