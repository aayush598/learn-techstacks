# Packet loss

> **Packet loss** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Packet loss happens when packets are dropped and never reach destination. Causes include congestion, faulty links, bad buffers, firewall drops, and MTU issues.

## Why you care (senior lens)
Even small loss hurts TCP throughput and tail latency because of retransmits and congestion control. In distributed systems, loss appears as timeouts, retries, and jitter.

## How it works, step by step
1. Sender transmits packets into network path.
2. Queue overflows, noisy link, or policy drop causes packet loss.
3. For TCP, missing ACK triggers retransmit; cwnd may shrink.
4. For UDP, app sees missing datagram unless it implements recovery.
5. Persistent loss degrades throughput and increases latency.

## Picture the flow
```mermaid
flowchart TD
  N8aace3ec18["Sender"]
  Nba6159c192["packets 1,2,3,4,5"]
  Ne04008c88b["Network drops 3"]
  N1294cd5486["TCP receiver ACKs 1,2,2,2... sender retransmits 3"]
  Nab6f8187b7["Throughput dips; latency spikes for affected requests"]
  N8aace3ec18 --> Nba6159c192
  Nba6159c192 --> Ne04008c88b
  Ne04008c88b --> N1294cd5486
  N1294cd5486 --> Nab6f8187b7
```

## A concrete example
A cross-AZ service had 0.5% packet loss from a bad NIC. HTTP p99 jumped from 40ms to 600ms due to TCP retransmits. Metrics showed retransmit rate correlated with one node. Fix: drain node, replace hardware, monitor retransmits per host.

## Design decisions and trade-offs
- Monitor loss/retransmits per path and node.
- Use redundancy and health-based routing.
- Keep queues/buffers tuned; avoid bufferbloat.
- For UDP apps, add FEC/retransmit logic as needed.

## Common mistakes (and how to avoid them)
- Ignoring small loss because average latency looks ok.
- Blaming app code before checking network loss.
- No per-AZ/path visibility.
- Overloaded queues causing avoidable drops.

## Production checklist
- Define SLOs/alerts for packet loss signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- Packet loss %, retransmit rate.
- TCP timeout/recovery events.
- Path/host-specific drop counters.
- p99 latency correlation with loss.

## Senior-level interview answer
"Packet loss is dropped packets on path. Small loss can severely impact TCP tail latency and throughput. I debug with per-hop/node metrics, correlate retransmits with p99, and isolate bad paths/nodes quickly. Senior engineers treat loss as a capacity/health signal, not random noise."

## Quick self-check
- Can I draw the packet loss path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
