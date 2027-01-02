# East-west traffic

> **East-west traffic** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
East-west traffic is traffic between services inside the data center/cluster (service-to-service). North-south is client-to-service traffic entering/leaving the system.

## Why you care (senior lens)
Microservices create heavy east-west traffic. It affects latency, bandwidth cost, security, and observability. Many teams secure north-south but ignore east-west, leaving lateral-movement risk.

## How it works, step by step
1. Client enters via gateway (north-south).
2. Gateway calls internal services; services call other services (east-west).
3. Traffic stays inside cluster/VPC across nodes/pods.
4. Needs service discovery, load balancing, mTLS, retries, tracing.
5. Volume often exceeds north-south in microservices.

## Picture the flow
```mermaid
flowchart TD
  N8f9bfe9d13["User"]
  N2c985d1d88["API GW (north-south)"]
  Nc17d19f752["GW"]
  N12c500ed0b["orders"]
  N84d5eaf713["payments"]
  Nd8881e462b["ledger (east-west)"]
  N7a8f85268d["inventory (east-west)"]
  N757639ea66["All internal hops need authz, timeout, telemetry"]
  N8f9bfe9d13 --> N2c985d1d88
  N2c985d1d88 --> Nc17d19f752
  Nc17d19f752 --> N12c500ed0b
  N12c500ed0b --> N84d5eaf713
  N84d5eaf713 --> Nd8881e462b
  Nd8881e462b --> N12c500ed0b
  N12c500ed0b --> N7a8f85268d
  N7a8f85268d --> N757639ea66
```

## A concrete example
A monolith had mostly north-south traffic. After splitting to 20 microservices, east-west calls multiplied 10x, saturating node NICs and adding latency. They added mesh telemetry, mTLS, reduced chatty calls, and used async events where possible.

## Design decisions and trade-offs
- Observe and control east-west with mesh/proxies.
- Encrypt and authorize internal hops (zero trust).
- Minimize chatty synchronous east-west calls.
- Capacity plan for internal bandwidth.

## Common mistakes (and how to avoid them)
- Only securing edge traffic.
- No visibility into internal service calls.
- Chatty microservice chains.
- Ignoring east-west cost in cloud.

## Production checklist
- Define SLOs/alerts for east-west traffic signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- East-west request rate/latency/errors per service pair.
- Internal bandwidth/NIC utilization.
- mTLS/authz denials inside cluster.
- Trace fan-out depth.

## Senior-level interview answer
"East-west traffic is internal service-to-service communication; in microservices it dominates. I treat it as first-class: secure with mTLS/authz, observe with traces/metrics, and reduce unnecessary chatter. Senior engineers watch fan-out and internal saturation, not just ingress."

## Quick self-check
- Can I draw the east-west traffic path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
