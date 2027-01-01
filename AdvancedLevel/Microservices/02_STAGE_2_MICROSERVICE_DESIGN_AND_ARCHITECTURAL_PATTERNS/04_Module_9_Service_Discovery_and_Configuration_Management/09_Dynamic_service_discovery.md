# Dynamic service discovery

> **Dynamic service discovery** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Dynamic service discovery automatically tracks a constantly changing fleet — instances appearing, disappearing, and changing health — and propagates endpoint updates to callers with minimal delay, unlike static config.

## Why you care
Autoscaling, rolling deploys, spot instances, and self-healing change the endpoint set many times an hour. Discovery must react in seconds, not require redeploying consumers or editing config files.

## How it works, step by step
1. Instances register on startup and send heartbeats or are watched by the orchestrator.
2. Health checks continuously determine the live, ready endpoint set.
3. Changes are pushed to watchers (watch/stream/xDS) or polled with short intervals/TTL.
4. Clients or LBs update their local endpoint cache and drain removed instances.
5. Consumers always connect to current healthy endpoints without redeployment.

## Picture the flow
```text
Fleet change -> registry/orchestrator detects -> push/watch update -> client/LB cache updates
   (seconds, no config edits or consumer redeploy)
```

## A concrete example
An HPA adds 8 pods during a sale; Kubernetes endpoints update in seconds, and Envoy's EDS pushes the new pod IPs to all sidecars so traffic spreads immediately.

## Common mistakes
- Polling too infrequently (slow convergence) or too aggressively (overloading the registry).
- No push/watch support, relying on slow DNS TTL for rapid changes.
- Clients not refreshing caches or not handling endpoint removal mid-request.

## What to watch (metrics)
- Endpoint propagation latency (change → all clients updated), registry watch count, convergence time.

## 30-second interview answer
"Dynamic discovery continuously tracks ephemeral instances and pushes endpoint changes to clients/LBs via watch/stream (or short TTL polls), converging in seconds without redeploying consumers. I watch propagation latency and tune polling vs push to registry load."
