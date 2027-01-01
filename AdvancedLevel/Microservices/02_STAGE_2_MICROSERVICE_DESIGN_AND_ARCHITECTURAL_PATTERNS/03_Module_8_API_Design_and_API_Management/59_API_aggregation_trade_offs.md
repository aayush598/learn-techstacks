# API aggregation trade offs

> **API aggregation trade offs** · Module 8 — API Design and API Management

## The idea in plain words
API aggregation reduces client round-trips and payload waste, but it introduces a new component with its own latency, failure modes, and coupling — so you trade client simplicity for server-side complexity.

## Why you care
Aggregation is not free: it adds a hop, fans out to multiple services (multiplying failure probability), and can become a bottleneck or a hidden monolith if it accumulates business logic.

## The trade-offs
**Benefits**
- One client call instead of many → lower latency on slow networks.
- Tailored, smaller payloads → less bandwidth and client parsing.
- Hides backend topology changes from clients.

**Costs**
- Fan-out latency = slowest downstream (call in parallel with bounded timeouts).
- Failure amplification: N services → higher chance one fails; need partial fallbacks.
- Extra hop, caching complexity, and operational ownership.
- Risk of an aggregation layer turning into a distributed monolith with domain logic.

## Picture the flow
```text
Benefit: 10 client RTTs -> 1 RTT to aggregator (parallel fan-out inside DC)
Cost:    aggregator becomes a hop + failure fan-in + ownership burden
Decision: use when client-side calls dominate latency; skip when a single service suffices
```

## A concrete example
Aggregating 6 calls into one mobile BFF call cuts a 300 ms round-trip chain to ~60 ms, but requires timeouts and fallbacks so a slow reviews service doesn't fail the core checkout view.

## Common mistakes
- Aggregating everything "just in case", adding a needless hop.
- Sequential fan-out that makes aggregate latency the sum of all backends.
- Letting aggregators own business rules, duplicating domain logic.

## What to watch (metrics)
- Client calls per screen, aggregate p99 vs direct p99, partial-fallback rate, logic duplication.

## 30-second interview answer
"Aggregation trades a server-side hop and fan-out/failure complexity for fewer client round-trips and leaner payloads. I use it when network RTT to the client dominates, call backends in parallel with bounded timeouts and fallbacks, and keep domain logic out of the aggregator."
