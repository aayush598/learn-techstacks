# Health Check API — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Provide a well-defined HTTP/API endpoint that reports an instance's liveness, readiness, and dependency status for orchestrators and operators.

## Plain-English explanation (read this first)
This is the HTTP interface for health: `/health/live`, `/health/ready`, and an optional auth-gated `/status` for operators. Machine probes must be fast, local, and uncached (`Cache-Control: no-store`) so they never withdraw the whole fleet; detailed diagnostics belong behind access control and must not leak hostnames, versions, or secrets.

## How it works — step by step
1. Expose distinct live, ready, and operator status paths with 200/503 semantics.
2. Set Cache-Control: no-store so proxies never serve a stale 'healthy'.
3. Bound every check with short timeouts; use cached background dependency health.
4. Flip readiness to 503 on SIGTERM and drain in-flight requests before exit.
5. Auth-gate and redact detailed diagnostics; keep endpoints strictly read-only.

## Picture
```plaintext
GET /health/live  -> 200 OK | 503 (process stuck; orchestrator restarts)
GET /health/ready -> 200 OK | 503 (no new traffic; drain in-flight)
GET /status       -> 200 {version, uptime, components:{db,cache}, ...} (auth-gated, operator only)
  Machine probes: fast, local, no auth.   Diagnostics: detailed, access-controlled.
```
```mermaid
flowchart LR
  ORCH[Orchestrator / LB] -->|GET /health/ready| APP[Service Health Handler]
  ORCH -->|GET /health/live| APP
  OP[Operator / Monitoring] -->|GET /status (auth)| APP
  APP -->|local checks + cached dep status| RESP[Structured Status JSON
+ HTTP 200/503]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| /health/live | Minimal local check; failure triggers restart. |
| /health/ready | Can serve traffic; failure removes instance from endpoints. |
| /status | Optional detailed operator diagnostics (auth-gated). |
| HTTP 200/503 | Healthy vs not-ready/unhealthy status codes. |
| Cache-Control: no-store | Prevents intermediaries from caching probe replies. |
| Bounded check | Every internal check has a strict timeout. |
| Background health cache | Dependency state refreshed asynchronously. |
| SIGTERM drain | Flip readiness off before the process exits. |
| preStop hook | Delay allowing endpoint deregistration to propagate. |
| Operator diagnostics | Version, uptime, queue depth, component state. |
| Information disclosure | Leaking internal hostnames/versions/secrets. |
| Read-only endpoint | No query parameters that trigger actions. |

## Quick comparison

| Endpoint | Audience | Checks | Failure action | Principal call |
|---|---|---|---|---|
| /health/live | Orchestrator | Local process responsiveness | Restart container | Never check remote deps |
| /health/ready | LB / Service mesh | Local ability to serve | Remove from endpoints | Tolerate brief dep blips |
| /status or /health/detailed | Operators / monitoring | Components, version, queues | Info only (auth-gated) | Restrict + redact details |

## Rules you must not break
- Liveness and readiness are separate, with clear HTTP semantics and no cross-dependency liveness checks.
- Probes are fast, bounded, and uncached by intermediaries (Cache-Control: no-store).
- Detailed diagnostics are access-controlled and free of secrets/internal topology leakage.

## Numbers and limits to remember
- Probe response target: <10ms p99 with an internal check timeout <1s and orchestrator probe timeout 1-3s.
- Cache-Control: no-store / no-cache on all health endpoints so load balancers or CDNs never cache a stale 'healthy' response.
- Readiness flip on SIGTERM should happen within milliseconds; preStop/drain delay >= endpoint deregistration propagation time.

## What breaks in production (and the fix)
- **Health endpoint checks all dependencies:** Every instance returns 503 when one shared DB slows; orchestrators remove all endpoints and restart pods simultaneously. *Fix:* Keep liveness local; make readiness tolerant/degraded; avoid fleet-wide dependency-gated withdrawal.
- **Slow health check:** A hanging DB query blocks the probe past its timeout; kubelet marks the pod unready or dead despite the service being fine. *Fix:* Bound every check with short timeouts and use cached background health state.
- **Information disclosure via /health:** An unauthenticated detailed health endpoint leaks DB hostnames, versions, and internal service topology. *Fix:* Restrict detailed endpoints to internal/mesh access with auth; expose only minimal status publicly.

## What to measure
- health_endpoint_p99_latency and health_check_timeout_count.
- readiness_503_transition_count and liveness_restart_count.
- endpoint_registration_churn and in_flight_dropped_on_termination.
- diagnostic_endpoint_unauthorized_access_attempts.

## Security and privacy in plain words
- Machine probes often run unauthenticated on internal ports — restrict to internal network/mesh, never bind detailed diagnostics to public interfaces, and redact hostnames, versions, and connection details.
- Do not implement health endpoints that accept query parameters to trigger actions (e.g. ?reset=true); keep them strictly read-only.

## Real-world examples
1. Kubernetes' startup/liveness/readiness probe contracts and Envoy/ALB health-check configuration are the canonical consumers of health check APIs; Spring Boot Actuator (/actuator/health/liveness, /readiness) is a common implementation.
2. Google SRE guidance (health checks should be minimal and local for liveness) directly informs how production health APIs are scoped.

## Fast interview answers

### Q1. What is the difference between the 'Health Check' pattern and a 'Health Check API'?

**Answer:** The pattern covers the orchestration strategy (which probe triggers restart vs traffic removal). The Health Check API is the concrete interface: path design, HTTP status semantics, response shape, caching headers, timeouts, access control, and graceful-shutdown integration that make the strategy work reliably.

### Q2. What should a readiness endpoint check, and what should it avoid?

**Answer:** Readiness should verify local ability to serve (config loaded, listeners bound, essential local caches/warm-up complete, not shutting down). It should avoid making all instances fail simultaneously on a shared remote dependency — use degraded service or circuit breakers instead of withdrawing 100% of capacity for a brief DB blip.

### Q3. How do you prevent health endpoints from leaking sensitive information?

**Answer:** Keep machine probes minimal (status code only), cache-control: no-store, and put any detailed component/version diagnostics on a separate auth-gated endpoint restricted to the internal network/mesh with redacted hostnames and no credentials or stack traces.

## Mistakes to avoid
- A single /health endpoint doing synchronous checks of every remote dependency.
- Cached 'healthy' responses served by an intermediary proxy.
- Unauthenticated detailed status endpoints exposing internal hostnames and versions.

## 1-minute sign-off checklist
- [ ] Separate /health/live, /health/ready, and access-controlled /status endpoints.
- [ ] Bounded local checks with Cache-Control: no-store; no remote liveness checks.
- [ ] Readiness flips 503 on SIGTERM with preStop drain before exit.
- [ ] Detailed diagnostics restricted, redacted, and strictly read-only.
- [ ] Probe latency, timeouts, and endpoint churn instrumented.
