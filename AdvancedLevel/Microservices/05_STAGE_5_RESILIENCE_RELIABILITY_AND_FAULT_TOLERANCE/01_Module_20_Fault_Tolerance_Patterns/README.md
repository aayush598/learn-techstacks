# Module 20 — Fault Tolerance Patterns

> Senior-level, fast-learning resilience patterns. Focus on failure modes, blast radius, safe degradation, and measurable triggers.

## Topics
- [Fault tolerance fundamentals](01_Fault_tolerance_fundamentals.md)
- [Fault isolation](02_Fault_isolation.md)
- [Failure containment](03_Failure_containment.md)
- [Graceful degradation](04_Graceful_degradation.md)
- [Failover](05_Failover.md)
- [Failback](06_Failback.md)
- [Retry strategies](07_Retry_strategies.md)
- [Exponential backoff](08_Exponential_backoff.md)
- [Jitter](09_Jitter.md)
- [Retry budgets](10_Retry_budgets.md)
- [Retry storms](11_Retry_storms.md)
- [Circuit breaker](12_Circuit_breaker.md)
- [Circuit breaker states](13_Circuit_breaker_states.md)
- [Bulkhead isolation](14_Bulkhead_isolation.md)
- [Timeout management](15_Timeout_management.md)
- [Deadline propagation](16_Deadline_propagation.md)
- [Fallback strategies](17_Fallback_strategies.md)
- [Load shedding](18_Load_shedding.md)
- [Adaptive concurrency](19_Adaptive_concurrency.md)
- [Hedged requests](20_Hedged_requests.md)
- [Request hedging cancellation](21_Request_hedging_cancellation.md)
- [Health checks](22_Health_checks.md)
- [Liveness probes](23_Liveness_probes.md)
- [Readiness probes](24_Readiness_probes.md)
- [Startup probes](25_Startup_probes.md)
- [Failure detection](26_Failure_detection.md)
- [Redundancy](27_Redundancy.md)
- [Replication](28_Replication.md)
- [Redundant infrastructure](29_Redundant_infrastructure.md)
- [Single points of failure](30_Single_points_of_failure.md)
- [Chaos engineering](31_Chaos_engineering.md)
- [Fault injection](32_Fault_injection.md)
- [Failure simulation](33_Failure_simulation.md)

## Fast cheat sheet
- Timeouts bound waiting; retries must be bounded+jittered; breakers fail fast.
- Bulkheads isolate blast radius; shedding protects core journeys.
- Every pattern needs trigger metrics, fallback, and fault-injection tests.
