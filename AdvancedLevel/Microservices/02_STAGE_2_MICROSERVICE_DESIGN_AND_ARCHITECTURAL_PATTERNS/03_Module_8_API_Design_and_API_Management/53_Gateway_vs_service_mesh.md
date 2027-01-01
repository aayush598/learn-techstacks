# Gateway vs service mesh

> **Gateway vs service mesh** · Module 8 — API Design and API Management

## The idea in plain words
An API gateway manages north-south traffic (external clients → services); a service mesh manages east-west traffic (service ↔ service inside the cluster). They are complementary layers, not competitors.

## Why you care
Knowing where each belongs prevents duplicating policies or leaving gaps: consumer auth, quotas, and public API contracts belong at the gateway; mTLS, internal retries, traffic splitting, and service-to-service telemetry belong in the mesh.

## Comparison
| Aspect | API gateway | Service mesh |
| --- | --- | --- |
| Traffic direction | North-south (external) | East-west (internal) |
| Primary consumer | External clients/partners | Internal services |
| Identity | JWT/API keys/OAuth | Workload identity (SPIFFE) + mTLS |
| Key features | AuthN/Z, quotas, versioning, portal | mTLS, retries, canaries, circuit breaking |
| Deployment | Edge, often managed | Sidecars/ambient proxies per workload |

## Picture the flow
```text
External client -> [API Gateway: consumer auth, quotas, public contract]
   -> [Service Mesh: mTLS, routing, retries, telemetry] -> internal services
```

## A concrete example
A partner calls the public orders API through Kong (API key + quota); Kong routes to the orders service, whose Envoy sidecar uses mTLS to call inventory with retries and traces.

## Common mistakes
- Exposing internal services directly through the mesh without a gateway (no consumer auth/quotas).
- Doing mTLS/canary logic at the gateway for internal hops instead of in the mesh.
- Running both with overlapping retries, amplifying failures.

## What to watch (metrics)
- North-south vs east-west 4xx/5xx, duplicated retry layers, mTLS coverage, per-hop latency.

## 30-second interview answer
"Gateway handles north-south external traffic with consumer auth, quotas, and public contracts; the mesh handles east-west internal traffic with workload mTLS, routing, retries, and telemetry. They complement each other — I avoid overlapping retries between them."
