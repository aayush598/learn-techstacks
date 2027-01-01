# Retry storms

> **Retry storms** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
A retry storm is a positive-feedback collapse where failing requests are retried (often by multiple layers), multiplying load on an already struggling service and preventing it from ever recovering.

## Why you care
Retries at the client, gateway, and service mesh can compound multiplicatively (3 × 3 × 3 = 27× load). Understanding and preventing storms is essential because they turn small blips into long, self-sustaining outages.

## How a storm forms
1. A dependency slows or fails → timeouts produce errors.
2. Each layer retries independently → traffic multiplies.
3. Extra load makes the dependency slower → more timeouts → more retries.
4. Even after the root cause clears, queued retries keep the system down (metastable failure).

## Defenses
- Retry at **one layer only** (usually the immediate caller); disable retries elsewhere.
- Bound attempts + **retry budget** + exponential backoff with jitter.
- Circuit breaker to stop retrying a dead dependency.
- Deadlines propagated end-to-end so stale work is abandoned.
- Load shedding / admission control on the dependency side.

## Picture the flow
```text
Blip -> errors -> retries at 3 layers -> 27x load -> more errors -> sustained outage
   Defense: one retry layer + budget + breaker + backoff/jitter -> load stays bounded
```

## A concrete example
A DB briefly locks a table; clients, gateway, and sidecar each retry 3×, sending 27× queries and keeping the DB pinned long after the lock clears until a breaker and single-layer retries are enabled.

## Common mistakes
- Enabling retries blindly at every layer without knowing the amplification factor.
- Retrying with no jitter, synchronizing the whole fleet on the same retry instants.
- Ignoring metastability — the system stays down on retry load alone.

## What to watch (metrics)
- Load-amplification ratio (incoming vs dependency requests), retry rate, time to recover after root cause clears, breaker state.

## 30-second interview answer
"A retry storm is multiplicative retry load across layers that keeps a service down even after the original fault clears. I prevent it by retrying at one layer, capping attempts with a retry budget, adding backoff+jitter, and using breakers and deadlines."
