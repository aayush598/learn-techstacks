# Fault injection

> **Chaos engineering** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Fault injection is the practical technique of introducing specific faults (latency, errors, packet loss, resource exhaustion, process kills) to test how a system behaves under failure.

## Why you care
It validates timeouts, retries, circuit breakers, fallbacks, and failover paths against real failure modes rather than mocks — catching bugs that unit tests never exercise.

## Where and what to inject
- **Levels:** network (latency, jitter, drops, partitions), process (kill/pause), resource (CPU, memory, disk, FD), dependency (503, slow responses), data (corrupt/late messages).
- **Layers:** service mesh (Istio/Envoy fault injection), app-level test harness (Resilience4j/Toxiproxy), infra (chaos tooling killing pods/AZs), CI integration tests.
- **Targets:** a single instance, one AZ, one dependency, a small traffic slice.

## Picture the flow
```text
Baseline SLI -> inject: 200ms latency / 10% 503 to payment-svc -> observe breaker/fallback
   -> verify core SLI steady -> remove fault -> confirm full recovery
```

## A concrete example
An Istio `VirtualService` injects 5 s latency on 10% of calls to `inventory`; the team confirms checkout's 500 ms timeout and circuit breaker trigger the fallback without hurting checkout p99.

## Common mistakes
- Injecting unbounded faults with no abort guard or blast-radius cap.
- Injecting only in staging with topology/traffic unlike production.
- Not checking recovery after the fault is removed (stuck breakers, leaked connections).

## What to watch (metrics)
- SLI delta during injection, timeout/breaker/fallback activation, recovery time post-fault, guard aborts.

## 30-second interview answer
"Fault injection introduces controlled network, process, resource, or dependency faults — via mesh, proxies, or chaos tools — to validate timeouts, breakers, and fallbacks; I bound blast radius, guard with SLIs, and verify recovery afterward."
