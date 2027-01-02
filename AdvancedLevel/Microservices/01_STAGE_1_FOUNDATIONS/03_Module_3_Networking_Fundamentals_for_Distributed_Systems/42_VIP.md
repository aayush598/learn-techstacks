# VIP

> **VIP** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A VIP (Virtual IP) is an IP address not tied to one physical interface permanently; it can float between nodes or front a pool of backends. Clients connect to the VIP, while the system maps it to healthy instances.

## Why you care (senior lens)
VIPs provide stable endpoints for HA and load balancing. In failover systems, a VIP moves to standby; in L4 LB, VIP fronts many backends. Mismanaged VIP failover causes split-brain or downtime.

## How it works, step by step
1. Assign VIP to active node/LB.
2. Clients send traffic to VIP.
3. Health checks decide active owner/backend pool.
4. On failure, VIP moves (ARP/GARP update) or LB stops sending to bad backend.
5. Clients continue using same IP.

## Picture the flow
```mermaid
flowchart TD
  N0f558243fb["Clients"]
  N33a59a8605["VIP 10.0.0.100"]
  Nb04ba255b7["Active node A owns VIP"]
  N3efcabf0d3["Node A fails"]
  N547c6cbee5["health check fails"]
  Ne73d8b5a54["VIP moves to Node B"]
  N5cf908c174["GARP announces new MAC for VIP"]
  N80b94560f8["clients reach Node B"]
  N0f558243fb --> N33a59a8605
  N33a59a8605 --> Nb04ba255b7
  Nb04ba255b7 --> N3efcabf0d3
  N3efcabf0d3 --> N547c6cbee5
  N547c6cbee5 --> Ne73d8b5a54
  Ne73d8b5a54 --> N5cf908c174
  N5cf908c174 --> N80b94560f8
```

## A concrete example
A primary DB had a VIP. On primary failure, orchestrator promoted replica and moved VIP. Apps reconnected to same VIP address. They tuned ARP cache and connection retry behavior to reduce failover time.

## Design decisions and trade-offs
- Use VIP for stable endpoint during failover.
- Ensure fast but safe failover (fencing to avoid split brain).
- Monitor ARP propagation and client reconnect behavior.
- Combine with health checks and automation.

## Common mistakes (and how to avoid them)
- Split brain: two nodes claiming VIP.
- Slow failover detection.
- No client retry/timeout strategy after VIP move.
- Hardcoding backend IPs instead of VIP.

## Production checklist
- Define SLOs/alerts for vip signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- VIP owner changes, failover time.
- Health check failures triggering move.
- Connection errors around failover.
- ARP/GARP events.

## Senior-level interview answer
"A VIP is a floating/stable virtual address mapped to healthy active owner or backend pool. I use it for transparent failover, but pair with fencing, health checks, and measured failover drills. Senior engineers focus on split-brain prevention and client reconnection behavior."

## Quick self-check
- Can I draw the vip path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
