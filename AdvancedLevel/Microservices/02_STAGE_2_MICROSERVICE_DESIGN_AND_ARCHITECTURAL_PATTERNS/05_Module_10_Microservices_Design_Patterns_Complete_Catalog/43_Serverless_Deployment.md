# Serverless Deployment (FaaS / Managed Compute) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Deploy service logic as functions or scale-to-zero managed compute where the platform handles provisioning, scaling, and capacity.

## Plain-English explanation (read this first)
Run code as functions (AWS Lambda, Cloud Run) where the platform starts instances on demand and scales to zero when idle. You pay for actual execution and never patch servers, but cold starts, short execution limits, stateless design, and database connection caps shape what fits. Ideal for spiky, event-driven workloads.

## How it works — step by step
1. Make functions stateless and idempotent; keep state in external stores.
2. Minimize dependencies and layers to reduce cold starts.
3. Use RDS Proxy or a serverless-compatible datastore to avoid connection exhaustion.
4. Set concurrency limits and reserved capacity on critical functions.
5. Pin, scan, and sign packages; monitor cold-start p99 and cost per invocation.

## Picture
```plaintext
Event / HTTP Request -> [Managed Invoker: scale 0 -> N]
  -> [Stateless FunctionInstance + ephemeral /tmp] -> [Managed DB / Queue / Object Store]
  platform owns: capacity, health, scaling, patching; you own: code, config, IAM, budgets
```
```mermaid
flowchart LR
  E[Event / HTTP Trigger] --> INV[Managed Invoker
Auto-scale 0..N]
  INV --> F[Function Instance
stateless, bounded duration]
  F --> DB[(Managed DB / Queue / S3)]
  F --> OBS[Logs / Traces / Metrics]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| FaaS | Functions as a Service — run code without managing servers. |
| Cold start | Extra latency to initialize a new execution environment. |
| Warm invocation | Reusing an already initialized environment. |
| Scale to zero | No cost and no running instances when idle. |
| Stateless execution | Each invocation can run on any instance. |
| Execution timeout | Hard maximum duration of one function call. |
| Concurrency limit | Cap on simultaneous invocations. |
| RDS Proxy | Connection pooling layer for serverless DB access. |
| Reserved concurrency | Guaranteed capacity for a critical function. |
| Event source mapping | What triggers the function (queue, topic, HTTP). |
| Pay-per-use | Billed by requests and duration, not idle servers. |

## Quick comparison

| Dimension | Serverless / FaaS | Containers / VMs | Principal call |
|---|---|---|---|
| Scaling | Automatic 0→N, fast for bursts | Configured HPA/ASG | Serverless for spiky/unpredictable |
| Latency | Cold starts + platform variance | Warm instances, predictable | Containers for strict p99 |
| Ops toil | Minimal (no servers) | Orchestrator/patching | Serverless for small teams/glue |
| Cost | Per-use; high at steady heavy load | Per-resource; efficient at steady load | Compare on real duty cycle |

## Rules you must not break
- Handlers are stateless, idempotent, and bounded by platform duration limits.
- Connections/caches are externalized or pooled to survive scale-to-zero and scale-out.
- Cold-start and cost curves are measured against the workload's SLO and duty cycle.

## Numbers and limits to remember
- Cold start: provisioned concurrency or lighter runtimes can hold p99 <100-300ms; unprovisioned JVM/.NET cold starts can be 1-3s+ depending on initialization.
- Duration limits (e.g. AWS Lambda 15 min max) and payload/memory limits make long-running jobs, streaming, and large in-memory processing poor fits.
- Connection math: 1,000 concurrent function instances × 10 DB connections = 10,000 connections — use RDS Proxy/pooling or a serverless-compatible data store.

## What breaks in production (and the fix)
- **Cold-start SLO breach:** A latency-sensitive API path scales from zero and users hit multi-second initialization. *Fix:* Provisioned/minimum concurrency, lighter runtimes, smaller bundles, or move steady hot paths to containers.
- **DB connection exhaustion:** A burst scales functions to thousands, each opening DB connections and overwhelming the database. *Fix:* Connection proxy/pooler, per-function concurrency caps, and reserved capacity sized for max scale.
- **Non-idempotent event handlers:** At-least-once invocation re-runs a handler and duplicates writes or side effects. *Fix:* Idempotency keys/dedupe store, atomic state updates, and DLQ for poison events.

## What to measure
- cold_start_rate, init_duration_p99, and invocation_p99 (cold vs warm split).
- concurrent_executions vs account/function concurrency limits and throttle_count.
- downstream_connection_count and proxy saturation.
- cost_per_1k_requests and error/DLQ rate by function.

## Security and privacy in plain words
- Least-privilege per-function IAM roles and short-lived execution environments reduce blast radius; avoid broad wildcard permissions and embedded secrets.
- Function dependencies and layers are part of the supply chain — pin, scan, and sign artifacts; isolate untrusted inputs from execution environments.

## Real-world examples
1. AWS Lambda is the canonical FaaS platform, commonly paired with API Gateway, SQS/S3 triggers, and DynamoDB for event-driven, scale-to-zero workloads.
2. Cloud Run / Knative offer scale-to-zero containers, reducing cold-start and runtime lock-in while retaining serverless elasticity for stateless HTTP services.

## Fast interview answers

### Q1. When would you choose serverless over containers for a new service?

**Answer:** For spiky or unpredictable traffic with low duty cycle, event-driven glue (S3→processing, queue consumers), scheduled jobs, or small teams wanting minimal ops toil. I avoid it for sustained high-throughput, strict low-latency p99, long-running computations, or workloads needing long-lived connections/stateful in-process caches.

### Q2. How do you mitigate cold starts on a user-facing serverless API?

**Answer:** Keep deployment packages small, lazy-load heavy modules, initialize reusable clients outside the handler, use faster-starting runtimes where feasible, and enable provisioned/minimum concurrency for steady baseline traffic. If p99 requirements still fail, that path belongs on warm containers.

### Q3. What is the hidden scaling hazard of serverless with a relational database?

**Answer:** Connection exhaustion. A burst can scale thousands of function instances, each opening a DB connection, overwhelming a database sized for far fewer clients. Use a connection proxy (RDS Proxy/PgBouncer), cap per-function concurrency, and size the database for the maximum concurrent scale.

## Mistakes to avoid
- Running sustained high-throughput, strict-p99 workloads on cold-start-prone functions without provisioned concurrency.
- Opening unbounded per-invocation DB connections.
- Assuming exactly-once invocation for state-changing event handlers.

## 1-minute sign-off checklist
- [ ] Duty cycle, latency SLO, and duration limits justify serverless.
- [ ] Handlers stateless and idempotent; retry/DLQ configured.
- [ ] Cold-start strategy (bundle size, runtime, provisioned concurrency) defined.
- [ ] DB connections pooled/proxied; concurrency limits and quotas set.
- [ ] Per-function least-privilege IAM and cost-per-request monitored.
