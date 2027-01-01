# Throttling

> **Throttling** · Module 8 — API Design and API Management

## The idea in plain words
Throttling is the broader control of request *rate or concurrency* to protect a system from overload — not just rejecting excess like rate limiting, but also delaying, queueing, or degrading work to stay within capacity.

## Why you care
Rate limiting enforces client quotas; throttling protects backend health by smoothing bursts and bounding in-flight work (concurrency throttling), which keeps tail latency bounded instead of collapsing queues.

## Forms of throttling
1. **Rate throttling:** cap requests/sec (token bucket / leaky bucket), delay or reject with `429`.
2. **Concurrency throttling:** cap simultaneous in-flight requests per service/tenant with bulkheads, return `503` or queue briefly.
3. **Adaptive throttling / load shedding:** tighten limits as latency or saturation rises (e.g. based on Little's Law / gradient).
4. **Priority throttling:** shed low-priority traffic first to preserve critical paths.

## Picture the flow
```text
Request -> concurrency + rate throttle -> within budget? forward
   -> over budget? brief queue / 429 / 503 + Retry-After
```

## A concrete example
Under a traffic spike, an API gateway holds requests in a 50 ms bounded queue and then sheds low-priority analytics calls with `503`, keeping checkout p99 under its SLO.

## Common mistakes
- Unbounded queues that turn a burst into minutes of stale latency (queueing collapse).
- Applying only rate throttling when the real constraint is concurrent connections or DB pool size.
- No priority differentiation, shedding critical requests along with noise.

## What to watch (metrics)
- In-flight concurrency, queue wait time, 429/503 throttle rate, p99 latency vs saturation.

## 30-second interview answer
"Throttling bounds rate or concurrency to keep a system within capacity, using token buckets, concurrency bulkheads, and adaptive load shedding. Unlike pure quota rate limiting, it aims to protect tail latency — with bounded queues and priority-based shedding."
