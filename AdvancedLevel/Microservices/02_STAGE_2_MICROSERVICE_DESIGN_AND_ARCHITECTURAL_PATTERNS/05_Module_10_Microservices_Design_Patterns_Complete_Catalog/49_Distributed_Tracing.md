# Distributed Tracing — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Track a single request's end-to-end path across services, queues, and databases as a tree of timed spans to pinpoint latency and failures.

## Plain-English explanation (read this first)
One user click can touch ten services. Distributed Tracing follows that single request as a tree of timed 'spans' across every hop, including message brokers, by passing a trace ID in headers and message attributes. It pinpoints exactly which call consumed 400ms or failed — if propagation is complete and sampling keeps the rare slow/error traces.

## How it works — step by step
1. Propagate W3C traceparent/tracestate over HTTP, gRPC, and broker headers.
2. Instrument inbound requests, outbound calls, DB queries, and publish/consume as spans.
3. Keep span attributes low-cardinality and free of PII/secrets.
4. Use tail-based sampling to retain 100% of errors and latency outliers.
5. Link exemplars from metric spikes to traces; monitor propagation coverage.

## Picture
```plaintext
Client [trace 4bf92f...]
  Gateway span (2ms)
    Order Service span (380ms)
      DB query span (12ms)
      Payment RPC span (350ms)  <-- bottleneck identified
        [traceparent via headers / message attributes]
  Broker publish span -> Consumer span (same trace_id)
```
```mermaid
flowchart LR
  C[Client
trace_id] --> G[Gateway Span]
  G --> O[Order Service Span]
  O --> DB[(DB Span)]
  O --> P[Payment RPC Span
350ms]
  O -->|traceparent in message headers| B[(Broker)]
  B --> W[Consumer Span
same trace_id]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Trace | The full tree of spans for one request. |
| Span | One timed operation inside a trace. |
| Parent/child span | Hierarchy showing which call triggered which. |
| W3C traceparent | Standard header carrying trace_id and span_id. |
| Baggage | Low-cardinality context propagated alongside the trace. |
| Context propagation | Carrying IDs across every synchronous/async hop. |
| Head-based sampling | Deciding at entry before knowing outcome. |
| Tail-based sampling | Deciding at collector after seeing errors/latency. |
| Exemplar | A trace ID attached to a metric spike. |
| Attribute cardinality | Distinct values of a span attribute (must stay small). |
| Critical path | The slowest branch that determines total latency. |
| Async propagation | Injecting context into queue/message headers. |

## Quick comparison

| Sampling | Head-based | Tail-based | Principal call |
|---|---|---|---|
| Decision point | At trace start | At collector after trace completes | Tail for error/tail retention |
| Error capture | May drop rare errors | Keeps 100% of errors/slow traces | Critical for incident debugging |
| Cost | Low (early drop) | Higher (buffer/decision state) | Balance against SLO/severity |

## Rules you must not break
- Trace context propagates across every synchronous and asynchronous hop.
- Sampling retains 100% of errors and latency outliers (tail-based or error-forcing).
- Span attributes are bounded/low-cardinality and free of PII/secrets.

## Numbers and limits to remember
- Typical sampling: 1-10% baseline head sampling + 100% retention of error traces and traces above the latency threshold via tail-based rules.
- Trace-latency overhead target: instrumentation + propagation should add <1ms p99 per hop; collector export is async/buffered.
- Span attribute cardinality guard: bound distinct values per attribute (e.g. no user_id, no raw URI); one high-cardinality attribute can break the tracing backend.

## What breaks in production (and the fix)
- **Broken propagation across async:** A service publishes to Kafka without injecting traceparent; the consumer starts a disconnected trace, hiding half the workflow. *Fix:* Standardized OTel instrumentation for brokers and propagation contract tests asserting trace continuity.
- **Sampled away the incident:** Head-based 1% sampling drops the few failing requests; on-call has no traces for the Sev1. *Fix:* Tail-based rules retaining 100% of errors/high-latency traces, plus force-trace flag for debug sessions.
- **Cardinality/PII explosion:** Span attributes include raw URLs or user IDs; backend costs spike and PII lands in traces. *Fix:* Attribute allow-list, redaction in the collector, and CI checks on instrumentation.

## What to measure
- trace_propagation_coverage_rate by hop (synchronous and async) — primary correctness SLI.
- sampled_trace_rate, error_trace_retention_rate, and tail_sampling_dropped_count.
- collector_queue_depth and trace_export_lag.
- exemplar_link_rate from metric spikes to traces.

## Security and privacy in plain words
- Trace baggage/attributes must never carry tokens, PII, or secrets — they propagate widely and are retained across systems; enforce redaction in collectors.
- Tracing backends hold service topology and request metadata; restrict access and encrypt retention, especially for multi-tenant environments.

## Real-world examples
1. OpenTelemetry (OTel) with W3C Trace Context + Jaeger/Tempo/vendor backends is the modern standard; Google's Dapper paper originated production distributed tracing at scale.
2. Uber's Jaeger and Netflix's tracing work highlighted the criticality of async propagation and tail-based sampling to capture the rare slow/error traces that matter.

## Fast interview answers

### Q1. Why is tail-based sampling often preferred over head-based for production?

**Answer:** Head-based sampling decides at the entry point before knowing whether a request will fail or be slow, so a 1% rate can discard exactly the rare error/tail traces you need in an incident. Tail-based sampling decides at the collector after the trace completes, allowing 100% retention of errors and latency outliers while sampling normal traffic — at the cost of collector buffering.

### Q2. How do you maintain trace continuity across a message broker?

**Answer:** Inject W3C traceparent/tracestate into message headers or attributes on publish and extract them in the consumer to continue the trace (or link traces for long-decoupled workflows). Without this, the consumer starts a new trace and the end-to-end picture is broken; verify with propagation tests.

### Q3. What should NOT be put in span attributes or baggage?

**Answer:** High-cardinality values (user_id, raw URI, session ID, order ID as an attribute) and sensitive data (PII, tokens, secrets). High-cardinality attributes inflate backend cost and break queries; baggage propagates to every downstream hop and is widely retained, so keep it to low-cardinality, non-sensitive context like tenant tier.

## Mistakes to avoid
- Propagating trace context only over HTTP and forgetting queues/events.
- Uniform head sampling that drops error and slow traces.
- Putting raw URLs, user IDs, or PII into span attributes/baggage.

## 1-minute sign-off checklist
- [ ] W3C traceparent propagated across HTTP, gRPC, and message headers.
- [ ] Tail-based/error-forcing sampling retains 100% of errors and tail outliers.
- [ ] Low-cardinality span attributes; PII/secrets redacted in collector.
- [ ] Exemplars link metrics to representative traces.
- [ ] Propagation coverage and collector lag instrumented.
