# Log Aggregation — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Ship structured logs from every service instance to a central, indexed store so distributed systems can be searched, correlated, and alerted on.

## Plain-English explanation (read this first)
With hundreds of short-lived containers, reading local log files is impossible. Log Aggregation ships every service's logs to one central searchable store in a consistent structured JSON format, with a trace/correlation ID on every line. That lets you reconstruct one user's journey in seconds — and needs schemas, redaction, and volume budgets so logs stay useful and affordable.

## How it works — step by step
1. Emit structured JSON (timestamp, level, service, version, trace_id, tenant_tier, message).
2. Ship via stdout collector (Fluent Bit / OTel Collector) with bounded local buffering.
3. Parse, redact PII/secrets, and enrich in the collector before storage.
4. Index only low-cardinality fields; tier hot search (7-30d) vs cold archive.
5. Alert on ingestion lag and dropped ERROR/audit lines.

## Picture
```plaintext
Service stdout -> [Node Agent / Fluent Bit / OTel Collector]
   -> [Central Pipeline: parse, redact, enrich, sample]
   -> [Search Store: hot 7-30d | warm/cold archive]
   query by: trace_id, service, version, level, tenant_tier, @timestamp
```
```mermaid
flowchart LR
  S1[Service Pods
structured JSON logs] --> COL[Collector / Fluent Bit
parse + redact + enrich]
  COL --> PIPE[Central Pipeline]
  PIPE --> HOT[(Hot Index
7-30d)]
  PIPE --> COLD[(Cold Archive
compliance retention)]
  TR[Traces / Metrics] -.->|correlate on trace_id| HOT
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Structured JSON log | Machine-parseable log with stable named fields. |
| Collector | Node/agent that gathers and forwards logs. |
| Log shipping | Moving logs off ephemeral instances. |
| Indexed field | A field searchable quickly in the central store. |
| Cardinality | Number of distinct values of a field. |
| Redaction | Removing secrets/PII before storage. |
| Retention tier | Different lifetimes/costs for hot vs cold data. |
| trace_id correlation | Pivoting from a trace to exact log lines. |
| Log level | DEBUG/INFO/WARN/ERROR severity. |
| Sampling | Keeping a fraction of high-volume routine logs. |
| Ingestion lag | Delay from emission to searchable. |
| Bounded buffer | Queue cap so logging cannot fill disk or block threads. |

## Quick comparison

| Signal | Structured Logs | Metrics | Traces | Principal call |
|---|---|---|---|---|
| Best for | Discrete events, errors, forensic detail | Aggregated trends, SLOs, alerts | Request flow across services | Use all three; logs for 'what exactly happened' |
| Cost driver | Volume × retention × index fields | Series cardinality | Spans × sampling rate | Control volume, cardinality, and sampling |
| Query | Search/filter by fields | Aggregate/time-series | Trace-by-ID / latency tree | Correlate via shared trace_id |

## Rules you must not break
- Logs are structured with a consistent schema and trace/correlation IDs.
- Sensitive data is redacted before storage; retention and deletion policies are enforced.
- Logging is non-blocking with bounded buffering; it never causes service outages.

## Numbers and limits to remember
- Volume budgeting: a 100-service fleet at 1,000 RPS/service logging 2 lines/request ≈ 200k lines/s — sample DEBUG/INFO, keep 100% of ERROR and audit events.
- Index cost driver: indexing every unique field (especially raw URI/user_id) explodes storage; index a fixed set of low-cardinality fields and keep the rest as unindexed text.
- Hot→cold tiering example: 7-30 days hot/searchable, 90-365 days cold/cheap object storage, immutable archive for regulated audit logs.

## What breaks in production (and the fix)
- **Logging loop / disk fill:** An outage triggers a burst of ERROR logs; synchronous logging blocks threads or fills local disk, worsening the outage. *Fix:* Non-blocking async logging with bounded buffers, rate limiting per error type, and collector-side backpressure.
- **PII/secret leakage:** A stack trace or request-body log captures tokens or customer PII in a broadly searchable index. *Fix:* Collector-level redaction patterns, field allow-listing, secret scanning in CI, and restricted index ACLs.
- **Uncorrelatable logs:** Services log different ID names or omit trace_id; reconstructing an incident requires manual timestamp guessing. *Fix:* Standardize OTel semantic conventions and assert trace_id presence in log-schema tests.

## What to measure
- log_ingestion_rate, collector_buffer_usage, and dropped_log_lines_total (must be near zero for ERROR/audit).
- log_ingestion_lag (time from emission to searchable).
- trace_id_log_coverage_rate and schema_validation_failure_rate.
- log_storage_cost_per_service and redaction_rule_hit_count.

## Security and privacy in plain words
- Central logs are a high-value target: enforce RBAC/tenant isolation on log indices, encrypt at rest/in transit, and restrict access to production logs with audit trails.
- Never log authentication tokens, passwords, or raw PII; redact centrally as defense in depth and honor data-retention/erasure obligations.

## Real-world examples
1. The ELK stack (Elasticsearch/Logstash/Kibana), Grafana Loki, and OpenTelemetry Collector + vendor backends are the dominant log-aggregation architectures.
2. OpenTelemetry's semantic conventions standardize fields (service.name, trace_id, span_id, http.status_code) so logs, metrics, and traces correlate across services and vendors.

## Fast interview answers

### Q1. How do you keep log costs under control at high scale?

**Answer:** I treat logs as a budgeted product: emit structured INFO selectively (sample high-volume request logs), keep 100% of ERROR and audit events, index only low-cardinality fields, cap line/field sizes, and tier retention (hot searchable days, cold archive for compliance). Metrics handle aggregate trends, traces handle request flow, so logs need not carry every routine event.

### Q2. How do you prevent logging from causing an outage during an incident?

**Answer:** Use async non-blocking logging with bounded local buffers, collector-side rate limiting and backpressure, and independent collector capacity. Cap error-log repetition and verify with chaos tests that a 100× error burst does not exhaust disk or CPU on application instances.

### Q3. What fields must every log line carry in a microservices system?

**Answer:** At minimum: timestamp, level, service.name, version, environment, trace_id, span_id, and tenant/correlation context (plus structured event-specific fields). The trace_id is what lets you pivot from a metric alert or trace straight to the exact log lines across every service that touched the request.

## Mistakes to avoid
- Ad-hoc printf/free-text logs with no trace_id or stable schema.
- Logging raw request/response bodies containing PII or tokens.
- Synchronous unbounded logging that blocks threads during error storms.

## 1-minute sign-off checklist
- [ ] Structured JSON schema with OTel fields and trace_id on every line.
- [ ] 100% ERROR/audit retention; sampled/summarized high-volume INFO.
- [ ] Central redaction of PII/secrets and field-level index allow-list.
- [ ] Bounded async buffering, rate limiting, and ingestion-lag alerts.
- [ ] Hot/cold retention tiers, RBAC, and encryption configured.
