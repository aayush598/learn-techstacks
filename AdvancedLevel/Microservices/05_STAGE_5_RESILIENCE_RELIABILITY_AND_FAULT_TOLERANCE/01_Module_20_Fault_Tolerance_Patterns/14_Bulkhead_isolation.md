# Bulkhead isolation

> **Bulkhead isolation** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
A bulkhead partitions resources (threads, connections, queues, capacity) into separate pools per dependency or workload, so exhaustion in one pool cannot starve the others — like watertight compartments in a ship.

## Why you care
A single slow downstream can otherwise consume every thread in a shared pool, taking down unrelated features. Bulkheads keep healthy paths alive while one dependency fails.

## How it works, step by step
1. Allocate a bounded pool (thread pool, semaphore, connection pool, queue) per dependency or tenant.
2. Route each outbound call through its own pool with a timeout and bounded queue.
3. When a pool fills, reject/fail fast (or shed load) for that dependency only.
4. Other pools continue serving normally.
5. Size pools against concurrency limits and available capacity (avoid over-subscription).

## Picture the flow
```text
Checkout -> [pool: payments (20)] -> payment-svc  (full -> fail fast)
         -> [pool: inventory (20)] -> inventory-svc (healthy, unaffected)
         -> [pool: recs    (10)] -> rec-svc       (slow, isolated)
```

## A concrete example
A service uses Resilience4j bulkheads with separate semaphore limits per downstream; when the recommendation pool of 10 is saturated, only recommendations fail fast while payments and inventory continue.

## Common mistakes
- Thread-pool bulkheads with huge queues (latency balloons; queue is just a hidden wait).
- Too many pools fragmenting capacity and wasting threads.
- No timeout on calls holding bulkhead slots (slots leak until pool locks up).

## What to watch (metrics)
- Pool active/concurrent calls, queue depth, rejections per bulkhead, saturation duration.

## 30-second interview answer
"Bulkheads give each dependency its own bounded concurrency pool/queue so a slow backend fills only its own compartment and fails fast, leaving healthy features unaffected — like ship compartments. I keep queues short and pair every bulkhead with a timeout."
