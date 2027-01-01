# API performance optimization

> **API performance optimization** · Module 8 — API Design and API Management

## The idea in plain words
API performance optimization reduces latency and increases throughput by cutting wasted work: fewer round-trips, smaller payloads, caching, compression, batching, and efficient data access.

## Why you care
Slow APIs hurt user experience, tie up connections/threads, and cascade into retries that amplify load. Measure first (p95/p99), then target the real bottleneck.

## Techniques
1. **Reduce round-trips:** aggregation, batching, HTTP/2 multiplexing, keep-alive/pooling.
2. **Shrink payloads:** field selection, pagination, compression (gzip/br/zstd), binary formats (Protobuf).
3. **Cache:** CDN/HTTP caching with ETag/Cache-Control, app cache, DB query cache.
4. **Optimize data access:** indexes, avoid N+1 queries, read replicas, denormalized materialized views.
5. **Async offload:** return `202 Accepted` for slow work instead of blocking the request.
6. **Bound concurrency:** timeouts, bulkheads, load shedding to protect tail latency.

## Picture the flow
```text
Measure p99 -> profile -> pick lever: cache | batch | compress | index | async
   -> re-measure -> guard with performance budgets + regression tests
```

## A concrete example
A list endpoint drops from 900 ms to 80 ms p99 by adding a composite index, enabling gzip, capping `limit` at 50, and using cursor pagination instead of deep OFFSET.

## Common mistakes
- Optimizing without measuring (guessing the bottleneck).
- Compressing tiny payloads (CPU cost exceeds savings) or high-entropy data (no gain).
- Caching user-specific responses without proper `Cache-Control: private` / keying.

## What to watch (metrics)
- p50/p95/p99 latency per route, throughput, payload bytes, cache hit ratio, DB query count per request.

## 30-second interview answer
"I optimize APIs by measuring p99 first, then cutting round-trips (aggregation, pooling), payload size (pagination, compression, Protobuf), and backend cost (indexes, caching, avoiding N+1), guarding gains with performance budgets."
