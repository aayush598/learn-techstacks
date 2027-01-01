# Remote Procedure Invocation (RPC / REST / gRPC) — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Synchronous request/response calls where one service invokes an operation on another over the network as if it were a local call.

## Plain-English explanation (read this first)
Service A calls a function in Service B over the network as if it were local. REST uses URLs and HTTP verbs; gRPC uses typed Protobuf contracts and HTTP/2 for speed. It feels simple, but the network can fail, stall, or lose the reply — so callers still need timeouts, bounded retries, idempotency keys for writes, and versioned contracts.

## How it works — step by step
1. Define a versioned contract (OpenAPI for REST, .proto for gRPC).
2. Generate typed client/server stubs and run consumer-driven contract tests.
3. Set connection and request timeouts plus a deadline propagated from the caller.
4. Retry only transient errors with jitter; add Idempotency-Key on side-effecting calls.
5. Publish compatible changes first (expand), migrate clients, then remove old fields (contract).

## Picture
```plaintext
Caller Service --[timeout + deadline + trace + idempotency-key]--> Callee Service
                       |                                          |
                       +<--- response / error (may be lost) ------+
  Contract: OpenAPI/Protobuf + schema registry + consumer-driven tests
```
```mermaid
flowchart LR
  A[Caller Service
Client SDK + Deadline] -->|HTTP/2 gRPC or REST| B[Callee Service
Server Handler]
  B --> C[(Private DB)]
  A -.->|timeout / retry with jitter| A
  A -.->|circuit breaker| B
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| RPC | Calling a remote function as if it were a local method. |
| REST | Resource-oriented HTTP style using verbs and URLs. |
| gRPC | High-performance RPC over HTTP/2 with Protobuf. |
| Protobuf | Compact binary schema-based serialization. |
| Stub | Generated client code that hides the network call. |
| Serialization | Converting objects to bytes for transmission. |
| Contract | The agreed schema and error semantics between services. |
| Idempotency-Key | A client token so a retried write executes only once. |
| Network fallacy | Assuming the network is reliable, free, and instantaneous. |
| Backward compatibility | New server works with old clients. |

## Quick comparison

| Dimension | gRPC / Protobuf | REST / JSON | Principal call |
|---|---|---|---|
| Performance | Binary, HTTP/2 multiplexing; low overhead | Text, easier caching/CDN | gRPC for internal low-latency/high-QPS |
| Contract | Strict .proto + codegen | OpenAPI, more loosely enforced | gRPC reduces schema drift |
| Debuggability | Needs tooling for binary payloads | curl-readable | REST friendlier externally |
| Streaming | Native bi-directional streaming | SSE / chunked only | gRPC for streaming workflows |

## Rules you must not break
- Every call has a deadline propagated from the initiator and a timeout strictly less than it.
- Every state-changing operation carries an idempotency key accepted and persisted by the callee.
- Contracts are versioned and backward-compatible; consumers are verified by contract tests.

## Numbers and limits to remember
- Serialization: Protobuf is typically 3-10x smaller and faster to encode/decode than JSON, reducing p99 latency on high-QPS internal hops.
- Retry budget: with 3 retries and full jitter, expected attempts ≈1.1-1.3x under normal conditions but can spike under failures — cap retries to <=10% of request volume.
- Timeout setting: callee timeout should be ~p99.9 of its own work + network headroom, and caller's deadline must exceed the full chain budget.

## What breaks in production (and the fix)
- **Ambiguous timeout / duplicate side effects:** Caller times out after callee committed; retry duplicates the payment or shipment. *Fix:* Idempotency-key store with atomic result persistence; return cached result on duplicate key.
- **Retry amplification:** Several hops retry independently during a brownout, turning a 5% error rate into full saturation. *Fix:* End-to-end retry budget, full jitter, circuit breakers, and disable retries for non-idempotent calls.
- **Schema drift:** Provider renames a field; consumers fail at runtime despite passing unit tests. *Fix:* Consumer-driven contract tests, schema registry compatibility checks, and expand/contract rollout.

## What to measure
- rpc_p99_latency and error_rate by method, caller, and callee version.
- deadline_exhausted_rate, retry_count_per_request, and idempotency_conflict_rate.
- circuit_breaker_open_total and bulkhead_rejection_count.
- contract_test_pass_rate and schema_compatibility_violations in CI.

## Security and privacy in plain words
- Internal RPC must use mTLS with workload identity (SPIFFE) and method-level authorization — internal network location is not an authentication mechanism.
- Validate all inputs at the callee boundary (never trust internal callers) and propagate audit context (actor, tenant, trace) in signed headers/metadata.

## Real-world examples
1. Google's Stubby and its open successor gRPC were built for high-throughput internal RPC with deadlines, cancellation, and typed contracts across thousands of services.
2. Uber and Netflix use gRPC/Protobuf for latency-sensitive internal hops while exposing REST/GraphQL at the external edge for client flexibility.

## Fast interview answers

### Q1. Why is 'remote procedure call' a dangerous abstraction?

**Answer:** Because it hides eight failure modes behind a function call: partial failure, network latency, timeouts, retries, ordering, serialization/schema drift, backpressure, and security boundaries. A local call either returns or throws; an RPC can execute and lose the response, or retry and duplicate side effects. Principal design makes these explicit via deadlines, idempotency keys, contracts, and circuit breakers.

### Q2. How do you decide between REST and gRPC for a new internal service?

**Answer:** I look at the workload and consumers: high-QPS, low-latency, strongly-typed internal links with streaming benefit from gRPC/Protobuf; externally-facing APIs, browser consumers, and cacheable resource-oriented reads favor REST/JSON. I also weigh team tooling and debuggability. Either way, deadlines, mTLS, contract tests, and idempotency are mandatory.

### Q3. A caller got a timeout on a 'create payment' RPC, but the payment succeeded. How do you design against this?

**Answer:** Require the caller to generate an idempotency key before the call; the callee stores the key atomically with the created payment and returns the same payment ID on any retry with that key. The caller can then safely retry or query by key. I'd also ensure the callee's commit and outbox event happen in one transaction so downstream effects match the retry outcome.

## Mistakes to avoid
- Treating RPC as a transparent local function call with no deadlines or idempotency.
- Retrying non-idempotent operations without an idempotency key.
- Sharing generated server/client model classes directly with the database schema (leaking internal storage contracts).

## 1-minute sign-off checklist
- [ ] Contract-first API with compatibility checks and consumer-driven tests.
- [ ] Absolute deadline propagated; per-call timeout < deadline.
- [ ] Idempotency key persisted atomically for all state-changing operations.
- [ ] Bounded retries with jitter, circuit breaker, and bulkhead.
- [ ] mTLS workload identity and method-level authorization.
