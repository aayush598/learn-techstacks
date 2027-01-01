# Load balancing

> **Load balancing** · Module 8 — API Design and API Management

## The idea in plain words
Load balancing distributes incoming API requests across multiple healthy backend instances so no single instance is overwhelmed and failures are hidden from clients.

## Why you care
At the API layer, load balancing pairs with health checks, retries, and timeouts to deliver availability and scale. Choosing the right algorithm and health signal affects both throughput and tail latency.

## Algorithms
- **Round-robin / weighted:** even or capacity-proportional distribution.
- **Least connections / least request:** sends to the least-busy backend (good for variable request cost).
- **Hash (client IP, user ID, header):** stickiness/session affinity and cache locality.
- **Consistent hashing:** minimizes remapping when backends are added/removed.
- **Locality/zone-aware:** prefer same-zone backends to avoid cross-AZ hops.

## Health and resilience
1. Active health checks (probe endpoints) + passive ejection on 5xx/timeouts.
2. Connection pooling per backend; outlier detection (Envoy).
3. Retries only to a *different* healthy instance, with a total deadline and idempotency.
4. Panic threshold when too few healthy hosts remain.

## Picture the flow
```text
API requests -> LB (alg: least-request + zone-aware) -> healthy backend pool
   -> eject failing instance -> retry on another (if safe) -> return
```

## A concrete example
An Envoy sidecar uses least-request load balancing with outlier detection; when one instance starts returning 503s, it is ejected for 30s and traffic shifts to healthy pods in the same zone.

## Common mistakes
- Retrying against the same failing backend instead of a different one.
- Ignoring zone locality and paying cross-AZ latency/data charges.
- Sticky sessions that create hot instances and uneven load after scaling.

## What to watch (metrics)
- Per-backend request distribution/skew, health-check pass rate, outlier ejections, p99 latency.

## 30-second interview answer
"I combine zone-aware least-request balancing with active health checks and passive outlier ejection, plus bounded retries to a different healthy instance. I avoid naive sticky sessions that create hotspots and watch distribution skew."
