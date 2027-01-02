# When NOT to use service mesh

> **When NOT to use service mesh** · Module 25 — Service Mesh and Traffic Management

## The idea in plain words
When NOT to use service mesh is a service mesh and traffic management concept that shapes how systems behave under real load, failures, and change. At senior/staff/principal level, you care about the mechanism, the failure modes, the trade-offs, and how to operate it safely.

## Why you care (senior lens)
In production, when not to use service mesh decisions show up as latency, outages, security gaps, cost, or developer friction. Strong engineers can explain not just "what it is" but "when to use it, when not to, what breaks, and what signals to watch."

## How it works, step by step
1. Define the problem when not to use service mesh solves and the boundary where it applies.
2. Understand the core mechanism and data/control flow for when not to use service mesh.
3. Identify critical dependencies, state, and invariants around when not to use service mesh.
4. Model failure modes for when not to use service mesh: overload, bad config, partial failure, stale state, and dependency outage.
5. Choose safe defaults, limits, rollout strategy, and rollback path for when not to use service mesh.
6. Instrument when not to use service mesh so you can prove health and debug quickly.

## Picture the flow
```mermaid
flowchart TD
  N24af4f4b7a["Input/change/request"]
  Na417c37e90["when not to use service mesh decision point"]
  N6ae6a23569["apply policy/mechanism"]
  N3e7b92e2b9["success path + telemetry"]
  N8e71e4c200["failure path: detect"]
  Nc58ff5e3a3["contain"]
  N4ccb1142eb["fallback"]
  Nd4fe2da9ce["recover"]
  N24af4f4b7a --> Na417c37e90
  Na417c37e90 --> N6ae6a23569
  N6ae6a23569 --> N3e7b92e2b9
  N3e7b92e2b9 --> N8e71e4c200
  N8e71e4c200 --> Nc58ff5e3a3
  Nc58ff5e3a3 --> N4ccb1142eb
  N4ccb1142eb --> Nd4fe2da9ce
```

## A concrete example
A platform team introduced when not to use service mesh to solve a recurring production issue. They defined clear config, safe defaults, and metrics. During an incident, the team used dashboards and logs to see whether when not to use service mesh was behaving as designed, rolled back a bad change, and protected the critical user path.

## Design decisions and trade-offs
- Correctness vs availability for when not to use service mesh: stricter guarantees can reduce availability or increase latency.
- Simplicity vs power: richer behavior helps edge cases but increases operational burden (when not to use service mesh context).
- Cost vs resilience: extra redundancy/capacity improves safety but costs more.
- Speed of delivery vs governance: guardrails prevent incidents but add process.

## Common mistakes (and how to avoid them)
- Using when not to use service mesh without clear SLOs, limits, or ownership.
- No rollout/rollback plan for when not to use service mesh config or behavior changes.
- Ignoring when not to use service mesh failure modes and only testing the happy path.
- Missing telemetry for when not to use service mesh, making incidents guesswork.
- Over-engineering when not to use service mesh when a simpler mechanism would work.

## Production checklist
- Clear owner, runbook, and escalation path for when not to use service mesh.
- Safe defaults, limits, and tested rollback for when not to use service mesh.
- Metrics, logs, traces, and alerts for when not to use service mesh normal and failure states.
- Capacity/load test and failure-injection test for when not to use service mesh.
- Documented trade-offs and "when not to use when not to use service mesh".

## What to watch (metrics)
- Latency (p50/p95/p99), error rate, saturation, and throughput related to when not to use service mesh.
- Change failure rate and rollback frequency for when not to use service mesh.
- Resource/cost footprint and noisy-neighbor signals around when not to use service mesh.
- Signal of degraded dependency or stale state related to when not to use service mesh.

## Senior-level interview answer
"When NOT to use service mesh is about controlling behavior at a specific system boundary. I'd explain the mechanism, then discuss failure modes, safe defaults, and observability. At senior/staff level I focus on blast radius, trade-offs, rollout safety, and how to keep the system debuggable under pressure."

## Principal-level depth (signals & strategy)
- Define invariants and non-goals so teams don't misuse when not to use service mesh.
- Make the safe path the default path; dangerous options require explicit intent (when not to use service mesh context).
- Plan migration/adoption: compatibility, deprecation, and org-wide enablement.
- Tie technical metrics to business outcomes (SLOs, cost, incident rate).

## Quick self-check
- Can I explain when not to use service mesh in one minute and also go deep for 10 minutes?
- Do I know when not to use service mesh failure modes, mitigations, and rollback?
- What metric proves when not to use service mesh is healthy?
- When would I NOT use when not to use service mesh?
