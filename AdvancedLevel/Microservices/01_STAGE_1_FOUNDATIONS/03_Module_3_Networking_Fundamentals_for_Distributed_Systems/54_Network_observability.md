# Network observability

> **Network observability** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Network observability is the ability to understand network behavior using metrics, logs, traces, and flow data. It answers: is the network healthy, where is latency/loss, and what changed?

## Why you care (senior lens)
In distributed systems, app symptoms often come from network paths. Without observability, teams guess. Senior engineers instrument L3-L7 signals and correlate with deploys/topology.

## How it works, step by step
1. Collect metrics: latency, drops, retransmits, conn errors, DNS, TLS.
2. Collect flow logs/packet metadata (VPC flow logs, eBPF).
3. Trace requests across services with IDs.
4. Visualize topology and service dependency maps.
5. Alert on golden signals and anomalies; use runbooks for diagnosis.

## Picture the flow
```mermaid
flowchart TD
  N6250ee8774["User error spike"]
  N1d67fe3147["trace shows timeout between svc A and B"]
  N1e5acc548b["metrics show retransmits/loss on node X"]
  Nb573489d13["flow logs show drops to port 5432"]
  N36e0e96e3e["root cause: SG change blocked DB"]
  N6250ee8774 --> N1d67fe3147
  N1d67fe3147 --> N1e5acc548b
  N1e5acc548b --> Nb573489d13
  Nb573489d13 --> N36e0e96e3e
```

## A concrete example
A p99 spike appeared after deploy. Network observability showed no packet loss but rising TCP connect latency to one AZ. Tracing pinned it to cross-AZ calls after bad locality config. Fix restored zone-local routing.

## Design decisions and trade-offs
- Instrument by layer (DNS/TCP/TLS/HTTP).
- Correlate network signals with app traces and deploy events.
- Keep high-cardinality data controlled (sampling/aggregation).
- Use eBPF/flow logs where packet capture is too heavy.

## Common mistakes (and how to avoid them)
- Only app logs, no network metrics.
- No correlation IDs across hops.
- Packet capture everywhere (costly) with no metrics baseline.
- Alert fatigue without SLO-based signals.

## Production checklist
- Define SLOs/alerts for network observability signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- DNS/TCP/TLS/HTTP error and latency metrics.
- Drops/retransmits/conntrack saturation.
- Flow log deny patterns.
- Topology-aware p99 by path/AZ/region.

## Senior-level interview answer
"Network observability combines metrics, flows, logs, and traces to explain path behavior. I instrument per layer and correlate with deploys and topology. Senior engineers make network issues provable quickly, reducing MTTR and avoiding blame loops."

## Quick self-check
- Can I draw the network observability path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
