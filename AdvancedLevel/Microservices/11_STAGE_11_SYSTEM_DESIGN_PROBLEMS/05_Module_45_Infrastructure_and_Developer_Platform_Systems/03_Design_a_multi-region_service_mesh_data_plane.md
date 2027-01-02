# Design a multi‑region service mesh data plane

> **Design a multi‑region service mesh data plane** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
A multi‑region service mesh data plane ensures that Envoy/Istio proxies deployed in different regions can forward traffic consistently, respecting global routing policies, session affinity, and safety‑critical fallbacks while minimizing cross‑region latency.

## Why you care
In a globally distributed system, clients expect low‑latency connectivity; the data plane must honor region‑aware routing, drain traffic gracefully during regional outages, and avoid trombone routing (traffic going far out of its way).

## Key design dimensions
1. **Region‑aware routing:** use LocalityLSC in Istio or equivalent in Linkerd so requests prefer nearby services; fall back to other regions only when the local service pool is empty or unhealthy.
2. **Cross‑region failover:** configure mesh failover rules that automatically shift traffic to a backup region when the primary region’s mesh reports health failure above a threshold.
3. **Session affinity with global awareness:** stick a client to a regional instance, but allow the session to migrate if the home region becomes unhealthy.
4. **Telemetry propagation:** ensure spans and metrics from regional proxies are tagged with the originating region and merged into a global trace ID for end‑to‑end observability.
5. **Config sync:** keep Envoy config (filters, listeners, clusters) in sync across regions via the control plane; use `syncperiod` and `watchdogs` to detect desync.

## Picture the flow
```text
Client → Regional Envoy (LSC) → Local service → If local unhealthy → Cross‑region fallback → Remote Envoy → Remote service → Response back through same path
```

## A concrete example
Istio deployed across 3 regions; `DestinationRule` sets `loadBalancingPolicy: ROUND_ROBIN` with `subsetLoadBalancer` weighted for local vs remote; a user in Asia hits the local gateway, which routes to a local service; if the local service pool reports 5xx > 10%, the gateway automatically sends a fraction of traffic to the Europe subset.

## Common mistakes
- Over‑relying on cross‑region traffic, increasing latency and cost.
- Mis‑configuring LSC weights, causing some regions to never receive traffic.
- Failing to propagate health status quickly, leading to stale traffic routing.

## What to watch (metrics)
- Regional traffic proportion, cross‑region failover latency, LSC weight distribution, 5xx rates per region, trace propagation completeness.

## 30-second interview answer
"A multi‑region data plane uses locality‑aware routing with automatic failover to other regions when the local service pool is unhealthy; I configure LSC weights, health‑based failover thresholds, and global telemetry correlation so users get fast, resilient connectivity regardless of region."
