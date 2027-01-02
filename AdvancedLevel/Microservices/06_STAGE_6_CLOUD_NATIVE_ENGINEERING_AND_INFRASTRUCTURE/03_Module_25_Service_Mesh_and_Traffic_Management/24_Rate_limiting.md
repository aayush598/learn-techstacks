# Rate limiting

> **Rate limiting** · Module 25 — Service Mesh and Traffic Management

## The idea in plain words
Rate limiting is a service mesh and traffic management concept that shapes how systems behave under real load, failures, and change. At senior/staff/principal level, you care about the mechanism, the failure modes, the trade-offs, and how to operate it safely.

## Why you care (senior lens)
In production, rate limiting decisions show up as latency, outages, security gaps, cost, or developer friction. Strong engineers can explain not just "what it is" but "when to use it, when not to, what breaks, and what signals to watch."

## How it works, step by step
1. Define the problem rate limiting solves and the boundary where it applies.
2. Understand the core mechanism and data/control flow for rate limiting.
3. Identify critical dependencies, state, and invariants around rate limiting.
4. Model failure modes for rate limiting: overload, bad config, partial failure, stale state, and dependency outage.
5. Choose safe defaults, limits, rollout strategy, and rollback path for rate limiting.
6. Instrument rate limiting so you can prove health and debug quickly.

## Picture the flow
```mermaid
flowchart TD
  N24af4f4b7a["Input/change/request"]
  Nf2c60eba7c["rate limiting decision point"]
  N6ae6a23569["apply policy/mechanism"]
  N3e7b92e2b9["success path + telemetry"]
  N8e71e4c200["failure path: detect"]
  Nc58ff5e3a3["contain"]
  N4ccb1142eb["fallback"]
  Nd4fe2da9ce["recover"]
  N24af4f4b7a --> Nf2c60eba7c
  Nf2c60eba7c --> N6ae6a23569
  N6ae6a23569 --> N3e7b92e2b9
  N3e7b92e2b9 --> N8e71e4c200
  N8e71e4c200 --> Nc58ff5e3a3
  Nc58ff5e3a3 --> N4ccb1142eb
  N4ccb1142eb --> Nd4fe2da9ce
```

## A concrete example
A platform team introduced rate limiting to solve a recurring production issue. They defined clear config, safe defaults, and metrics. During an incident, the team used dashboards and logs to see whether rate limiting was behaving as designed, rolled back a bad change, and protected the critical user path.

## Design decisions and trade-offs
- Correctness vs availability for rate limiting: stricter guarantees can reduce availability or increase latency.
- Simplicity vs power: richer behavior helps edge cases but increases operational burden (rate limiting context).
- Cost vs resilience: extra redundancy/capacity improves safety but costs more.
- Speed of delivery vs governance: guardrails prevent incidents but add process.

## Common mistakes (and how to avoid them)
- Using rate limiting without clear SLOs, limits, or ownership.
- No rollout/rollback plan for rate limiting config or behavior changes.
- Ignoring rate limiting failure modes and only testing the happy path.
- Missing telemetry for rate limiting, making incidents guesswork.
- Over-engineering rate limiting when a simpler mechanism would work.

## Production checklist
- Clear owner, runbook, and escalation path for rate limiting.
- Safe defaults, limits, and tested rollback for rate limiting.
- Metrics, logs, traces, and alerts for rate limiting normal and failure states.
- Capacity/load test and failure-injection test for rate limiting.
- Documented trade-offs and "when not to use rate limiting".

## What to watch (metrics)
- Latency (p50/p95/p99), error rate, saturation, and throughput related to rate limiting.
- Change failure rate and rollback frequency for rate limiting.
- Resource/cost footprint and noisy-neighbor signals around rate limiting.
- Signal of degraded dependency or stale state related to rate limiting.

## Senior-level interview answer
"Rate limiting is about controlling behavior at a specific system boundary. I'd explain the mechanism, then discuss failure modes, safe defaults, and observability. At senior/staff level I focus on blast radius, trade-offs, rollout safety, and how to keep the system debuggable under pressure."

## Principal-level depth (signals & strategy)
- Define invariants and non-goals so teams don't misuse rate limiting.
- Make the safe path the default path; dangerous options require explicit intent (rate limiting context).
- Plan migration/adoption: compatibility, deprecation, and org-wide enablement.
- Tie technical metrics to business outcomes (SLOs, cost, incident rate).

## Quick self-check
- Can I explain rate limiting in one minute and also go deep for 10 minutes?
- Do I know rate limiting failure modes, mitigations, and rollback?
- What metric proves rate limiting is healthy?
- When would I NOT use rate limiting?
