# Application Metrics — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Expose numeric time-series measurements (RED/USE, business SLIs) from services to drive SLOs, dashboards, and alerting.

## Plain-English explanation (read this first)
Metrics are cheap numeric time series — request rate, error ratio, latency histograms, queue depth — used for SLOs, dashboards, burn-rate alerts, and autoscaling. Unlike logs, they aggregate across thousands of instances. Two rules matter most: measure user-facing SLIs with histograms (averages hide tails), and keep label cardinality strictly bounded (one user_id label can crash the time-series DB).

## How it works — step by step
1. Define user-journey SLIs (availability = good/total, latency = fraction under threshold).
2. Emit RED (Rate, Errors, Duration histograms) and USE (Utilization, Saturation, Errors).
3. Choose histogram buckets around SLO thresholds.
4. Allow-list labels; normalize URLs into route templates (/orders/:id).
5. Alert on multi-window error-budget burn, with exemplars linking spikes to traces.

## Picture
```plaintext
Service -> [Metrics SDK / OTel] -> [/metrics scrape or OTLP push]
   -> [TSDB: Prometheus / Mimir / managed]
   -> SLI recording rules -> SLO burn-rate alerts -> dashboards & autoscalers
   Labels: service, method, status, tenant_tier (NEVER user_id / raw URI)
```
```mermaid
flowchart LR
  S[Service
OTel Metrics] --> P[(TSDB
Prometheus/Mimir)]
  P --> RR[Recording Rules
SLIs]
  RR --> SLO[SLO + Burn-Rate Alerts]
  RR --> D[Dashboards]
  RR --> ASG[Autoscaling / HPA]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| SLI | Service Level Indicator — a measured user-facing signal. |
| SLO | Service Level Objective — target for an SLI over a window. |
| Error budget | Allowed failure time (99.9% ≈ 43min/28d). |
| Burn rate | How fast the error budget is being consumed. |
| RED method | Rate, Errors, Duration for services. |
| USE method | Utilization, Saturation, Errors for resources. |
| Histogram | Distribution of latency observations in buckets. |
| Buckets | Latency ranges used to compute p95/p99. |
| Label cardinality | Distinct label combinations → number of time series. |
| TSDB | Time-Series Database (Prometheus/Mimir). |
| Recording rule | Precomputed SLI query. |
| Exemplar | Trace ID linked to a histogram bucket. |
| Multi-window alert | Fast + slow burn windows to reduce noise. |

## Quick comparison

| Metric type | Counter | Gauge | Histogram | Principal call |
|---|---|---|---|---|
| Behavior | Monotonic cumulative | Point-in-time value | Distribution of observations | Pick for the question |
| Examples | requests_total, errors_total | in_flight_requests, queue_depth | request_duration_seconds | Histograms for latency SLOs |
| Pitfall | Resets on restart (use rate()) | Can miss brief spikes | Wrong buckets hide tails | Bucket around SLO thresholds |

## Rules you must not break
- SLIs are derived from user-visible requests and tie directly to SLOs/error budgets.
- Latency is measured with histograms; label cardinality is strictly bounded.
- Alerts are actionable, tied to runbooks/owners and error-budget burn.

## Numbers and limits to remember
- Cardinality math: 5 services × 20 routes × 5 statuses × 3 tiers = 1,500 series; adding user_id with 10M values → ~15 billion series (TSDB failure).
- Error budget: 99.9% ≈ 43min/28d, 99.95% ≈ 21min/28d, 99.99% ≈ 4.3min/28d; burn-rate alerts catch fast and slow exhaustion.
- Scrape/export cadence: 15-60s for service metrics, 10-30s for autoscaling signals; keep scrape CPU <1-2% of service budget.

## What breaks in production (and the fix)
- **Cardinality explosion:** A developer adds `user_email` as a label; TSDB memory spikes and monitoring collapses during the very incident it should catch. *Fix:* Label allow-list in instrumentation SDK/CI, path templating, and cardinality budget alerts per metric.
- **Average latency hides tail:** Dashboard shows 40ms average while p99 is 4s and users time out. *Fix:* Histograms with SLO-aligned buckets and p95/p99/p99.9 SLIs on dashboards and alerts.
- **Alert fatigue:** Hundreds of raw threshold alerts page on noise; real SLO breaches are ignored. *Fix:* Multi-window burn-rate alerts, runbook + owner for every page, and error-budget policy.

## What to measure
- sli_availability and sli_latency (good/total) per user journey over 28d.
- error_budget_remaining and burn_rate by window (1h/5m, 6h, 3d).
- active_series_count per metric and cardinality_growth_rate.
- metric_exemplar_count and scrape_health / export_lag.

## Security and privacy in plain words
- Metrics endpoints (/metrics) can reveal internal topology, versions, and traffic patterns; restrict access to the monitoring network and avoid encoding PII/tenant identifiers in labels.
- Metrics pipelines should be isolated from application failure domains so monitoring survives the outage it observes.

## Real-world examples
1. Google's SRE book defines SLIs/SLOs/error budgets and multi-window burn-rate alerting, now standard practice with Prometheus/Mimir and OpenTelemetry metrics.
2. The RED method (Tom Wilkie) and USE method (Brendan Gregg) are widely adopted heuristics for choosing service- and resource-level metrics.

## Fast interview answers

### Q1. Why are histograms essential instead of average latency?

**Answer:** Averages collapse the distribution and hide bimodal tails: 99 requests at 10ms and 1 request at 10s averages ~110ms, looking healthy while 1% of users time out. Histograms preserve the distribution so you can compute p95/p99/p99.9 and the exact fraction of requests under the latency SLO, and attach exemplars to investigate outliers.

### Q2. How do you prevent cardinality explosions in metrics?

**Answer:** Enforce a strict label allow-list in the metrics SDK/CI, normalize high-cardinality identifiers (route templates instead of raw URLs, tenant tiers instead of user IDs), set per-metric series budgets, and alert on active_series_count growth before the TSDB is impacted.

### Q3. How should alerts be designed for an SLO-driven team?

**Answer:** Page on fast error-budget burn (e.g. 14.4× over 1h AND 5m) for user-visible SLOs with an owner and runbook, ticket slow burn (6×/6h, 1×/3d), and eliminate raw single-metric threshold pages that lack user impact. Tie release pace to remaining error budget.

## Mistakes to avoid
- Using unbounded labels like user_id or raw request URI.
- Alerting on average latency or CPU alone without user-facing SLO context.
- No exemplars/trace links, making metric spikes uninvestigable.

## 1-minute sign-off checklist
- [ ] User-facing SLIs and 28d SLOs defined per critical journey.
- [ ] RED/USE metrics with histograms bucketed around SLO thresholds.
- [ ] Label allow-list, path templating, and active-series budget enforced.
- [ ] Multi-window burn-rate alerts with owners and runbooks.
- [ ] Exemplars link metric spikes to traces; /metrics access restricted.
