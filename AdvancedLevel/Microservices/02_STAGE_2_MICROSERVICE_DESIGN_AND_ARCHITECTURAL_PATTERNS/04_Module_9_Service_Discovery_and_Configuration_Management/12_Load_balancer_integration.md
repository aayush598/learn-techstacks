# Load balancer integration

> **Load balancer integration** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Load balancer integration connects discovery to traffic routing: the LB consumes the live endpoint list from the registry/orchestrator and distributes requests across healthy instances automatically.

## Why you care
It is the bridge that turns "we know where instances are" into "traffic actually reaches them without manual config". Tight integration enables zero-touch scaling, rolling deploys, and fast failover.

## How it works, step by step
1. Discovery/control plane maintains the healthy endpoint set (with metadata like zone/version).
2. LB subscribes via EDS/xDS, DNS, API poll, or orchestrator hooks (e.g. Kubernetes Endpoints).
3. LB updates its upstream pool without dropping existing connections.
4. It applies balancing (least-request, zone-aware, consistent hash) and ejects unhealthy outliers.
5. Endpoint removal drains in-flight requests before the instance is killed.

## Picture the flow
```text
Registry/Orchestrator --EDS/watch/API--> Load Balancer upstream pool
   Client -> LB -> healthy backend (zone-aware, outlier-ejected)
```

## A concrete example
Envoy's Endpoint Discovery Service (EDS) receives pod IP updates from Istio's control plane and rebalances traffic in milliseconds as a Deployment rolls out.

## Common mistakes
- Manually configuring LB upstreams (static lists drift from the dynamic fleet).
- Slow endpoint propagation causing traffic to terminated instances during deploys.
- Ignoring zone locality, paying cross-AZ latency and transfer costs.

## What to watch (metrics)
- Endpoint update propagation latency, healthy upstream count, 502/503 during endpoint churn, cross-zone traffic %.

## 30-second interview answer
"LB integration feeds live discovery endpoints into the balancer via watch/xDS/EDS or orchestrator hooks, so scaling and deploys update routing automatically. Key concerns are propagation speed on termination, outlier ejection, and zone-aware routing."
