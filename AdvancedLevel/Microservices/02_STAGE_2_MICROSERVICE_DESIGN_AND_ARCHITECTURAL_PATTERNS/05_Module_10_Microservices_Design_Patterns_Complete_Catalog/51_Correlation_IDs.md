# Correlation IDs — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Attach a stable identifier to a request at entry and propagate it through every service, log, message, and external call to tie the journey together.

## Plain-English explanation (read this first)
A Correlation ID is one unique tag generated at the edge and carried through every service call, queue message, and log line for a request. It lets you grep all logs for one customer action in seconds, and lets support ask the customer for the ID shown on an error screen. It is simpler than a trace ID and always present (never sampled away).

## How it works — step by step
1. Generate a random ID at the edge (or strictly validate a trusted partner ID).
2. Return it in response headers and error payloads for support.
3. Auto-forward it with shared HTTP/gRPC/broker middleware.
4. Bind it to the logging context so every line includes it automatically.
5. Validate format/charset to block log injection; scope log queries by tenant.

## Picture
```plaintext
Edge: generate/accept X-Correlation-Id: c7f3... (validate format/length)
  -> Gateway -> Order Service -> Kafka message header -> Worker -> Payment API
  every log: {correlation_id: 'c7f3...', service, ...}
  support lookup by correlation_id -> complete cross-service timeline
```
```mermaid
flowchart LR
  C[Client] -->|X-Correlation-Id| G[Gateway]
  G -->|propagate| O[Order Service]
  O -->|header in message| B[(Broker)]
  B --> W[Worker
logs same ID]
  O --> L[Central Logs
query by correlation_id]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Correlation ID | One stable ID tying logs/events for a request. |
| X-Request-Id | Common HTTP header name. |
| Edge generation | Minting the ID at the first entry point. |
| Propagation middleware | Shared code that forwards the ID everywhere. |
| Logging context | Thread/async-local context adding the ID to every log. |
| trace_id vs correlation_id | Trace ID has spans + sampling; correlation ID is always present. |
| Saga ID | Workflow-level ID that can double as correlation key. |
| Log injection | Forging log lines by supplying unsafe characters in an ID. |
| UUIDv4 / ULID | Random 128-bit ID formats; ULID is time-sortable. |
| Tenant scoping | Preventing cross-customer log lookup by ID. |
| Return-to-client | Sending the ID back for bug reports. |
| Coverage rate | Percentage of logs containing the ID. |

## Quick comparison

| Identifier | Correlation ID | Trace ID | Idempotency Key | Principal call |
|---|---|---|---|---|
| Purpose | Group logs/events for one request | Span tree + latency analysis | Dedupe a specific operation | Use each for its job |
| Scope | One user request or workflow | One traced execution | One logical command | Saga may carry both |
| Sampling | Present on all requests | May be sampled | Present on retries | Never sample correlation IDs |

## Rules you must not break
- Every request gets a validated correlation ID at the edge and returns it to the caller.
- The ID propagates across synchronous calls, async messages, and log lines automatically.
- Client-supplied IDs are validated/sanitized to prevent injection and cross-tenant confusion.

## Numbers and limits to remember
- ID format: 128-bit UUIDv4 or ULID (sortable by time) with strict regex validation (e.g. ^[a-zA-Z0-9_-]{8,64}$); reject/sanitize anything else.
- Propagation coverage target: 100% of service-to-service calls and broker messages carry and log the ID; measure via log-schema checks.
- Overhead: a single header/message attribute (~36 bytes) and one log field — negligible compared to the incident MTTR reduction.

## What breaks in production (and the fix)
- **ID dropped at a hop:** A new service or a hand-rolled HTTP client forgets to forward the ID; its logs are orphaned during an incident. *Fix:* Mandatory propagation middleware in shared clients + CI/log checks asserting correlation_id presence.
- **Log injection via client ID:** An attacker supplies a correlation ID containing newlines/fake log fields, forging audit entries or breaking log parsing. *Fix:* Strict format validation and structured JSON logging (not string concatenation) at the edge.
- **Cross-tenant ID collision:** Trusting client-supplied IDs allows one tenant to guess another's ID and correlate/query their logs. *Fix:* Mint server-side IDs (or namespace by tenant) and enforce tenant-scoped log access.

## What to measure
- correlation_id_log_coverage_rate by service (target 100%).
- correlation_id_propagation_gaps detected by trace/log mismatches.
- invalid_correlation_id_rejected_total and returned_in_response_rate.
- mean_time_to_reconstruct_request (incident MTTR proxy).

## Security and privacy in plain words
- Validate/sanitize incoming IDs (log-injection and injection-attack surface); use structured logging so user input can never forge log fields.
- Log search by correlation ID must enforce tenant/authorization scoping so it cannot be used to read another customer's events.

## Real-world examples
1. Zalando's X-Request-Id convention and OpenTelemetry Baggage/W3C Trace Context are common standards; many APIs return the correlation ID in responses for support triage.
2. Saga/workflow orchestrators often carry a saga/correlation ID across every participating service and message so the entire multi-service workflow can be queried end-to-end.

## Fast interview answers

### Q1. How is a correlation ID different from a trace ID?

**Answer:** A trace ID belongs to distributed tracing and comes with a span tree, timing, and sampling semantics; it may be sampled away on normal traffic. A correlation ID is a simpler, always-present request/workflow identifier used to tie logs and events together across services (including async/non-instrumented hops) and to communicate with support/customers. When tracing covers all hops, the trace ID often serves as the correlation ID.

### Q2. Should you trust a correlation ID sent by the client?

**Answer:** I validate it strictly (format/length/charset) if accepted for end-to-end correlation with a partner, but in multi-tenant or untrusted settings I prefer minting a server-side edge ID, returning it to the client, and using that as the authoritative key — preventing forged log fields and cross-tenant correlation. Structured JSON logging is essential either way.

### Q3. How do you ensure every service propagates the ID without relying on discipline?

**Answer:** Provide shared HTTP/gRPC client and server middleware plus broker instrumentation that automatically extract/inject the ID and bind it to the logging context, and add CI/contract checks or log-coverage monitors that alert on any service emitting logs without a correlation ID.

## Mistakes to avoid
- Generating a new ID at each hop, breaking end-to-end correlation.
- Logging raw client-supplied IDs via string concatenation (log injection).
- Omitting the ID from broker messages, orphaning async consumers.

## 1-minute sign-off checklist
- [ ] Edge generates/validates a random correlation ID and returns it in responses.
- [ ] Shared middleware propagates it across HTTP/gRPC/messages and logging context.
- [ ] Strict format validation prevents log injection.
- [ ] 100% log coverage verified per service; tenant-scoped log queries.
- [ ] Clear relationship to trace ID and saga ID documented.
