# Module 20 — Fault Tolerance Patterns

Plain-language, topic-specific notes for all 33 topics. Each file explains the idea with steps, a flow sketch, an example, mistakes, metrics, and a 30-second interview answer. Three files (03, 12, 13) also preserve a deep master reference appendix.

## How to learn this module fastest
Read 01–11 for fundamentals and retry discipline (isolation, containment, degradation, failover, retries/backoff/jitter/budgets/storms), 12–21 for active protection (circuit breakers, bulkheads, timeouts/deadlines, fallbacks, shedding, adaptive concurrency, hedging), and 22–33 for detection, redundancy, and validation (probes, replication, SPOFs, chaos/fault injection).

## Contents
- [01. Fault tolerance fundamentals](01_Fault_tolerance_fundamentals.md) — Keep serving through faults via redundancy, detection, containment, recovery, degradation.
- [02. Fault isolation](02_Fault_isolation.md) — Confine failures with resource/service/tenant/AZ boundaries.
- [03. Failure containment](03_Failure_containment.md) — Limit blast radius with timeouts, bulkheads, breakers, shedding, quarantine; + deep appendix.
- [04. Graceful degradation](04_Graceful_degradation.md) — Trade optional features for availability when dependencies fail.
- [05. Failover](05_Failover.md) — Detect failure, fence old primary, switch to healthy standby/replica.
- [06. Failback](06_Failback.md) — Safely return traffic to the recovered primary after syncing state.
- [07. Retry strategies](07_Retry_strategies.md) — Retry only transient, idempotent failures, bounded and delayed.
- [08. Exponential backoff](08_Exponential_backoff.md) — Double wait between retries, capped, with jitter.
- [09. Jitter](09_Jitter.md) — Randomize delays to prevent synchronized thundering herds.
- [10. Retry budgets](10_Retry_budgets.md) — Cap retries as a share of traffic to bound aggregate load.
- [11. Retry storms](11_Retry_storms.md) — Multiplicative retry load that sustains outages; prevent with budgets/breakers.
- [12. Circuit breaker](12_Circuit_breaker.md) — Stop calling a failing dependency and fail fast; + deep appendix.
- [13. Circuit breaker states](13_Circuit_breaker_states.md) — Closed/Open/Half-Open transitions and tuning; + deep appendix.
- [14. Bulkhead isolation](14_Bulkhead_isolation.md) — Separate bounded pools per dependency so one can't starve others.
- [15. Timeout management](15_Timeout_management.md) — Bound call waits from the SLO/deadline budget and cancel work.
- [16. Deadline propagation](16_Deadline_propagation.md) — Carry remaining end-to-end time budget down every hop.
- [17. Fallback strategies](17_Fallback_strategies.md) — Safe bounded alternatives (cache, default, skip, alternate).
- [18. Load shedding](18_Load_shedding.md) — Reject excess/low-priority load fast to protect admitted work.
- [19. Adaptive concurrency](19_Adaptive_concurrency.md) — Dynamically tune in-flight limits from latency (minRTT/AIMD).
- [20. Hedged requests](20_Hedged_requests.md) — Duplicate idempotent reads to cut tail latency.
- [21. Request hedging cancellation](21_Request_hedging_cancellation.md) — Propagate cancellation to kill losing/orphaned work.
- [22. Health checks](22_Health_checks.md) — Heartbeats/probes to detect and remove unhealthy instances.
- [23. Liveness probes](23_Liveness_probes.md) — Restart deadlocked processes based on local liveness only.
- [24. Readiness probes](24_Readiness_probes.md) — Gate traffic routing without restarting; add preStop drain.
- [25. Startup probes](25_Startup_probes.md) — Protect slow-booting apps from premature liveness kills.
- [26. Failure detection](26_Failure_detection.md) — Balance speed/accuracy via timeouts, heartbeats, gossip, quorum.
- [27. Redundancy](27_Redundancy.md) — Duplicate critical components with N+1 capacity across failure domains.
- [28. Replication](28_Replication.md) — Multiple data copies with sync/async, quorum, consistency trade-offs.
- [29. Redundant infrastructure](29_Redundant_infrastructure.md) — Remove SPOFs at every stack layer across AZs/regions.
- [30. Single points of failure](30_Single_points_of_failure.md) — Identify and eliminate any component whose loss is total.
- [31. Chaos engineering](31_Chaos_engineering.md) — Inject bounded failures to verify resilience hypotheses.
- [32. Fault injection](32_Fault_injection.md) — Practically introduce latency/errors/resource faults to test defenses.
- [33. Failure simulation](33_Failure_simulation.md) — Rehearse full failure scenarios and team/runbook response.

## One-page cheat sheet
- **Every dependency call:** timeout + deadline + bounded retry (backoff + jitter + budget) + bulkhead + circuit breaker + fallback.
- **Retry discipline:** transient + idempotent only; retry at one layer; ≤10% retry budget; honor `Retry-After`.
- **Breaker:** Closed (count failures) → Open (fail fast, cool-off) → Half-Open (limited probes) → Closed.
- **Probes:** startup = protect boot; liveness = restart (local only); readiness = route/drain (no heavy deps).
- **Overload:** load shedding + adaptive concurrency + preStop drain instead of unbounded queues.
- **Prove it:** redundancy across AZs + N+1 headroom + fencing on failover + chaos/fault injection drills.
