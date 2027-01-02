# Jitter

> **Jitter** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Jitter is variation in packet delay over time. Even if average latency is fine, high jitter means unpredictable arrival times, which hurts realtime systems and causes unstable application behavior.

## Why you care (senior lens)
Jitter matters for voice/video/gaming, but also for distributed systems: it creates timeout tuning pain, uneven replication, and tail-latency spikes.

## How it works, step by step
1. Packets traverse path with variable queueing/processing delays.
2. Some packets arrive quickly, others wait in congested buffers.
3. Inter-arrival timing varies (jitter).
4. Apps may need jitter buffers, adaptive timeouts, or sequencing.
5. Sustained jitter often indicates congestion or unstable routing.

## Picture the flow
```mermaid
flowchart TD
  N501971806b["Packet delays: 20ms, 22ms, 80ms, 25ms, 120ms"]
  Nbf50438406["Average maybe 53ms but experience unstable"]
  Nc02f9723d1["Realtime app buffers packets to smooth playback; API callers see rand..."]
  N501971806b --> Nbf50438406
  Nbf50438406 --> Nc02f9723d1
```

## A concrete example
A VoIP service had choppy audio despite acceptable average latency. Jitter was high due to congested uplink. Adding QoS for RTP and jitter buffer smoothing improved quality. For APIs, jitter came from noisy-neighbor CPU throttling.

## Design decisions and trade-offs
- Measure p95/p99 and variance, not just mean.
- Use QoS for realtime traffic.
- Keep timeouts/deadlines adaptive with bounds.
- Reduce queueing and noisy-neighbor effects.

## Common mistakes (and how to avoid them)
- Using only average latency.
- No jitter buffer for realtime streams.
- Aggressive timeouts in jittery networks.
- Ignoring host-level jitter from GC/CPU throttling.

## Production checklist
- Define SLOs/alerts for jitter signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Latency variance/jitter, p99-p50 gap.
- Packet delay variation, out-of-order packets.
- Timeout/retry spikes during jitter windows.
- Queue depth and CPU steal/throttling.

## Senior-level interview answer
"Jitter is delay variability. It breaks realtime quality and makes timeout tuning brittle. I diagnose by looking at latency distribution and queueing signals, then reduce congestion/noisy-neighbor causes. Senior engineers set SLOs on tails, not averages."

## Quick self-check
- Can I draw the jitter path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
