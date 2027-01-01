# Health Check — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Expose readiness, liveness, and startup probes so orchestrators can avoid routing to unhealthy instances and restart stuck processes.

## Plain-English explanation (read this first)
An orchestrator needs to know three different things: Has the app finished starting up? Is the process alive (not deadlocked)? Can it serve traffic right now? Kubernetes calls these startup, liveness, and readiness probes. Mixing them into one '/health' that also pings the database is a classic mistake: a brief DB blip makes every instance fail and turns a small problem into a total outage.

## How it works — step by step
1. Expose separate startup, liveness, and readiness checks.
2. Keep liveness strictly local (process alive, event loop responsive).
3. Make readiness reflect local ability to serve critical traffic.
4. Bound every check with a short timeout; a hanging probe is worse than a failing one.
5. On shutdown, flip readiness false immediately and drain in-flight requests.

## Picture
```plaintext
Kubernetes probes (distinct purposes):
  startupProbe:  slow boot (migrations, cache warm-up) -> delays liveness
  livenessProbe: process alive / event loop not deadlocked -> else RESTART
  readinessProbe: can serve critical traffic (local deps warm) -> else REMOVE from Service endpoints
  NEVER make liveness depend on remote DB/broker availability
```
```mermaid
flowchart LR
  K[Kubelet] -->|startupProbe| S[Startup: boot complete?]
  S -->|ok| L[livenessProbe
process alive?]
  L -->|fail| R[Restart Container]
  L -->|ok| RD[readinessProbe
ready for traffic?]
  RD -->|ok| EP[Add to Service Endpoints]
  RD -->|fail| RM[Remove from Endpoints
no restart]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Startup probe | Gives slow initialization time before liveness kicks in. |
| Liveness probe | Answers 'should the orchestrator restart this process?' |
| Readiness probe | Answers 'should the load balancer send traffic here?' |
| Shallow check | Checks only the local process. |
| Deep check | Also checks remote dependencies (use carefully). |
| Process health | Alive and not deadlocked. |
| Traffic readiness | Warm caches, config loaded, able to serve. |
| Probe interval/timeout | How often a probe runs and how long it may take. |
| Health flapping | Rapidly toggling healthy/unhealthy. |
| Endpoint withdrawal | Removing an instance from the load balancer. |

## Quick comparison

| Probe | Failure action | Should check | Must NOT check | Principal call |
|---|---|---|---|---|
| startupProbe | Delay liveness/restarts | Boot/migration/warm-up progress | Remote dependencies | Use for slow starts |
| livenessProbe | Restart container | Process responsiveness/deadlock | DB/broker/third-party | Keep minimal and local |
| readinessProbe | Remove from endpoints | Local ability to serve traffic | All-instance-wide remote outage | Avoid mass withdrawal |

## Rules you must not break
- Liveness never depends on remote downstream availability.
- Readiness reflects ability to serve, with failure removing (not restarting) the instance.
- Probes are cheap, fast, bounded, and integrated with graceful shutdown/draining.

## Numbers and limits to remember
- Typical starting values: liveness period 10-30s, timeout 1-3s, failureThreshold 3; readiness period 5-10s, failureThreshold 2-3; startupProbe period 5-10s with failureThreshold sized to max boot time (e.g. 30×5s = 150s).
- Rolling deploy drain: preStop sleep 5-15s (or until in-flight requests = 0) after readiness flips failing, aligned with load-balancer deregistration delay.
- Probe cost target: <1-5ms local check; zero DB queries for liveness.

## What breaks in production (and the fix)
- **Cascading readiness withdrawal:** Readiness checks the shared DB; a brief DB slowdown makes every pod unready, removing all instances and amplifying the outage. *Fix:* Keep liveness local; make readiness tolerant/degraded or use dependency circuit breakers instead of mass withdrawal.
- **Liveness kills during startup:** Long cache warm-up exceeds liveness threshold; Kubernetes restart-loops the pod forever. *Fix:* Add startupProbe with a generous boot budget so liveness starts only after initialization.
- **In-flight requests dropped on deploy:** Pod terminates immediately on SIGTERM while still in Service endpoints. *Fix:* Flip readiness failing, use preStop drain delay, and handle SIGTERM to finish in-flight work.

## What to measure
- readiness_probe_failure_rate and liveness_restart_count per deployment (restart storms).
- startup_duration_p99 vs startupProbe budget.
- in_flight_requests_dropped_on_termination (should be zero).
- endpoint_registration_churn (flapping endpoints indicate mis-tuned thresholds).

## Security and privacy in plain words
- Health endpoints often run unauthenticated on internal ports — never expose operational details, stack traces, or dependency credentials in their responses, and restrict access to the internal network/mesh.
- Do not allow health checks to trigger state-changing actions or leak tenant/data counts.

## Real-world examples
1. Kubernetes' three-probe model (startup/liveness/readiness) is the standard reference; countless outages have traced back to 'readiness checks the database' causing mass endpoint withdrawal.
2. Google SRE's recommendation that liveness checks be minimal and local, with readiness controlling load balancing, underpins modern orchestrator health design.

## Fast interview answers

### Q1. Why should liveness probes NOT check downstream dependencies?

**Answer:** Because liveness failure restarts the container. If every instance's liveness depends on a shared database or broker, a transient dependency outage restarts the entire fleet simultaneously, turning a brief slowdown into a restart storm and making recovery slower. Liveness should only detect a stuck/deadlocked local process; readiness handles traffic eligibility.

### Q2. How do you handle slow application startup without restart loops?

**Answer:** Use a startupProbe with a failure threshold covering the worst-case boot time (migrations, cache warm-up, JIT); kubelet disables liveness/readiness until startup succeeds. Once started, normal liveness/readiness thresholds apply.

### Q3. What is the correct shutdown sequence for zero dropped requests?

**Answer:** On SIGTERM: immediately mark readiness failing so the orchestrator/load balancer stops sending new requests, wait for endpoint deregistration to propagate (preStop delay or explicit drain), finish in-flight requests until their deadline, then exit. Verify with a deploy test asserting zero 502/503 during rolling updates.

## Mistakes to avoid
- One generic /health endpoint used for both liveness and readiness that queries every dependency.
- Aggressive liveness thresholds that restart pods during slow startup.
- Terminating pods without draining readiness/in-flight requests.

## 1-minute sign-off checklist
- [ ] Distinct startup, liveness, and readiness probes with documented semantics.
- [ ] Liveness strictly local; readiness avoids all-instance dependency withdrawal.
- [ ] Probe latency <5ms and bounded timeout; no heavy queries.
- [ ] startupProbe budget covers measured worst-case boot time.
- [ ] Graceful shutdown: readiness off → drain → exit; zero dropped requests.
