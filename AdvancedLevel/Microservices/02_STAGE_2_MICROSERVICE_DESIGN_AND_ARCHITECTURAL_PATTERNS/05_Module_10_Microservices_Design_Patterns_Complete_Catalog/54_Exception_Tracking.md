# Exception Tracking (Error Monitoring) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Capture, aggregate, deduplicate, and alert on unhandled errors and exceptions with stack traces, context, release, and user impact.

## Plain-English explanation (read this first)
Exception Tracking (Sentry, Bugsnag, OpenTelemetry error spans) catches unhandled errors, groups similar stack traces into one issue with a count, and attaches release, correlation ID, user tier, and breadcrumbs. It turns scattered error logs into a triage queue and can stop a canary when a new deploy introduces a new error — with strict PII/secret scrubbing and rate limiting.

## How it works — step by step
1. Instrument uncaught exceptions and rejected promises with release/commit SHA.
2. Fingerprint by stack signature so one bug is one issue with occurrences.
3. Attach correlation/trace ID and low-cardinality context (never raw bodies/secrets).
4. Scrub PII/secrets in both SDK and ingestion; rate-limit per fingerprint.
5. Wire new-error/affected-user spikes into release health and canary rollback gates.

## Picture
```plaintext
Throw / unhandled rejection -> [SDK: capture + scrub PII + breadcrumbs]
   -> [Group by fingerprint + release/version] -> [Triage queue]
   -> alert on NEW error in release or spike in affected users
   -> link to trace_id, logs, and deploy pipeline (auto-rollback gate)
```
```mermaid
flowchart LR
  APP[Service Runtime
SDK / OTel] -->|exception + context| TRK[Exception Tracker
fingerprint + dedupe]
  TRK --> SCRUB[PII / Secret Scrubbing]
  SCRUB --> UI[Triage / Release Health]
  UI -->|new error spike| ALERT[Alert / Canary Abort]
  UI -.->|trace_id| LOGS[Logs / Traces]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Fingerprint | Signature used to group similar errors into one issue. |
| Grouping / dedupe | Turning thousands of occurrences into one actionable bug. |
| Release health | Error comparison across versions/deploys. |
| Stack trace | Call chain showing where the exception occurred. |
| Breadcrumbs | Recent operations leading up to the error. |
| Correlation context | trace_id, release, tenant tier — not PII. |
| Affected users | Distinct users hitting an error (impact measure). |
| Rate limit per fingerprint | Caps duplicate events during an error storm. |
| PII scrubbing | Removing tokens/passwords/personal data before storage. |
| Error storm | A single bug generating huge event volume. |
| Canary abort gate | Automatic halt when a deploy introduces new errors. |
| OTel exception span | Exception recorded on the distributed trace. |

## Quick comparison

| Signal | Exception Tracking | Error Metrics | Error Logs | Principal call |
|---|---|---|---|---|
| Strength | Stack trace + grouping + triage | Rate/impact trends & SLOs | Forensic detail per event | Combine: metrics alert, tracker triages |
| Granularity | Per unique bug fingerprint | Aggregated counters | Per event | Trackers group, metrics measure |
| Cost control | Rate-limit/sample duplicates | Bounded cardinality | Volume × retention | Scrub PII everywhere |

## Rules you must not break
- Errors are deduplicated by stable fingerprint with release/version and correlation context.
- PII and secrets are scrubbed before storage; volume is bounded by rate limits.
- New/spiking errors in a release are wired into alerting and progressive-delivery gates.

## Numbers and limits to remember
- Volume guardrail: one uncaught error in a hot loop can generate 10k+ events/min — rate-limit per fingerprint (e.g. 100/min) and alert on the *rate* rather than storing every duplicate.
- Release-health gate example: abort canary if a new error fingerprint affects >0.1% of requests or >N distinct users within 10 minutes of rollout.
- Context budget: include IDs and low-cardinality flags, never raw request bodies or environment dumps; scrubbing runs both in SDK and server-side.

## What breaks in production (and the fix)
- **Error storm overwhelms tracker:** A broken deploy throws on every request; exception volume spikes costs and hides the signal. *Fix:* Per-fingerprint rate limiting, spike detection that alerts on rate, and canary/rollback integration.
- **PII in stack/local variables:** An exception handler captures a request object with passwords/tokens/customer data and ships it to a third-party tracker. *Fix:* SDK + server-side scrubbing, field allow-listing, and periodic sampling audits of stored events.
- **Errors invisible to release gates:** Tracker is only consulted manually; a new exception ships to 100% because canary checks only 5xx metrics. *Fix:* Wire release-health/error-fingerprint signals into progressive delivery and error-budget policy.

## What to measure
- new_error_fingerprints_per_release and affected_users_per_error.
- exception_rate_by_service/version and exception_storm_rate_limit_drops.
- release_health_status (healthy/regressed) and canary_abort_from_exceptions_total.
- scrub_rule_hits and pii_leak_audit_failures.

## Security and privacy in plain words
- Exception payloads frequently contain sensitive local state — enforce scrubbing in both SDK and ingestion pipeline, restrict access to error-tracking data, and honor data-residency/retention requirements (self-host if needed).
- Never attach secrets, tokens, or full personal data as 'context' to make debugging easier; use opaque IDs to look up authorized data instead.

## Real-world examples
1. Sentry and Bugsnag popularized release health and fingerprint-based grouping, integrating with CI/CD to flag or block deploys that introduce new exceptions.
2. OpenTelemetry error recording links exceptions to spans/traces so an error event pivots directly into the distributed trace that produced it.

## Fast interview answers

### Q1. How do you prevent an exception storm from overwhelming error tracking?

**Answer:** Rate-limit per fingerprint (keep 100% of new/unique errors, sample or cap repeats), alert on the exception *rate* and affected-user count rather than raw volume, and connect new-error detection to canary/rollback so the faulty deploy is reverted quickly instead of generating millions of duplicate events.

### Q2. What context should be attached to a captured exception?

**Answer:** Include service, version/commit SHA, environment, trace/correlation ID, user/tenant tier (not PII), recent breadcrumbs, and feature-flag state needed to reproduce — while scrubbing headers, request bodies, local variables, and secrets both in the SDK and server-side.

### Q3. How does exception tracking complement metrics and SLOs?

**Answer:** Metrics quantify user impact and drive SLO/burn-rate alerts ('error rate is 2%'), while exception tracking explains *why* ('new NullPointerException in checkout v2.14 affecting 1,200 users') and groups it into a triageable bug with a stack trace. Wiring new fingerprints into release gates turns that into automatic rollback.

## Mistakes to avoid
- Unbounded capture of repeated identical exceptions with no rate limiting.
- Attaching raw request bodies, tokens, or PII for 'easier debugging'.
- Treating exception tracking as a manual dashboard unrelated to release/CI gates.

## 1-minute sign-off checklist
- [ ] Uncaught errors/exceptions captured with stable fingerprinting and release SHA.
- [ ] Correlation/trace ID and low-cardinality context attached; secrets/PII scrubbed.
- [ ] Per-fingerprint rate limiting and new-error/affected-user alerts.
- [ ] Release-health signals integrated into canary/rollback gates.
- [ ] Retention, access control, and periodic scrubbing audits configured.
