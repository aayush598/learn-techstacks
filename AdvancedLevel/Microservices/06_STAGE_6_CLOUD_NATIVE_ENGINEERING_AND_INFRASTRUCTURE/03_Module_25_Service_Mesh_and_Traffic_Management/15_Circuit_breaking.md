# Circuit breaking

> **Circuit breaking** · Module 25 — Service Mesh and Traffic Management

## The idea in plain words
Circuit breaking is a service mesh and traffic management concept that shapes how systems behave under real load, failures, and change. At senior/staff/principal level, you care about the mechanism, the failure modes, the trade-offs, and how to operate it safely.

## Why you care (senior lens)
In production, circuit breaking decisions show up as latency, outages, security gaps, cost, or developer friction. Strong engineers can explain not just "what it is" but "when to use it, when not to, what breaks, and what signals to watch."

## How it works, step by step
1. Define the problem circuit breaking solves and the boundary where it applies.
2. Understand the core mechanism and data/control flow for circuit breaking.
3. Identify critical dependencies, state, and invariants around circuit breaking.
4. Model failure modes for circuit breaking: overload, bad config, partial failure, stale state, and dependency outage.
5. Choose safe defaults, limits, rollout strategy, and rollback path for circuit breaking.
6. Instrument circuit breaking so you can prove health and debug quickly.

## Picture the flow
```mermaid
flowchart TD
  N24af4f4b7a["Input/change/request"]
  Nae795f9036["circuit breaking decision point"]
  N6ae6a23569["apply policy/mechanism"]
  N3e7b92e2b9["success path + telemetry"]
  N8e71e4c200["failure path: detect"]
  Nc58ff5e3a3["contain"]
  N4ccb1142eb["fallback"]
  Nd4fe2da9ce["recover"]
  N24af4f4b7a --> Nae795f9036
  Nae795f9036 --> N6ae6a23569
  N6ae6a23569 --> N3e7b92e2b9
  N3e7b92e2b9 --> N8e71e4c200
  N8e71e4c200 --> Nc58ff5e3a3
  Nc58ff5e3a3 --> N4ccb1142eb
  N4ccb1142eb --> Nd4fe2da9ce
```

## A concrete example
A platform team introduced circuit breaking to solve a recurring production issue. They defined clear config, safe defaults, and metrics. During an incident, the team used dashboards and logs to see whether circuit breaking was behaving as designed, rolled back a bad change, and protected the critical user path.

## Design decisions and trade-offs
- Correctness vs availability for circuit breaking: stricter guarantees can reduce availability or increase latency.
- Simplicity vs power: richer behavior helps edge cases but increases operational burden (circuit breaking context).
- Cost vs resilience: extra redundancy/capacity improves safety but costs more.
- Speed of delivery vs governance: guardrails prevent incidents but add process.

## Common mistakes (and how to avoid them)
- Using circuit breaking without clear SLOs, limits, or ownership.
- No rollout/rollback plan for circuit breaking config or behavior changes.
- Ignoring circuit breaking failure modes and only testing the happy path.
- Missing telemetry for circuit breaking, making incidents guesswork.
- Over-engineering circuit breaking when a simpler mechanism would work.

## Production checklist
- Clear owner, runbook, and escalation path for circuit breaking.
- Safe defaults, limits, and tested rollback for circuit breaking.
- Metrics, logs, traces, and alerts for circuit breaking normal and failure states.
- Capacity/load test and failure-injection test for circuit breaking.
- Documented trade-offs and "when not to use circuit breaking".

## What to watch (metrics)
- Latency (p50/p95/p99), error rate, saturation, and throughput related to circuit breaking.
- Change failure rate and rollback frequency for circuit breaking.
- Resource/cost footprint and noisy-neighbor signals around circuit breaking.
- Signal of degraded dependency or stale state related to circuit breaking.

## Senior-level interview answer
"Circuit breaking is about controlling behavior at a specific system boundary. I'd explain the mechanism, then discuss failure modes, safe defaults, and observability. At senior/staff level I focus on blast radius, trade-offs, rollout safety, and how to keep the system debuggable under pressure."

## Principal-level depth (signals & strategy)
- Define invariants and non-goals so teams don't misuse circuit breaking.
- Make the safe path the default path; dangerous options require explicit intent (circuit breaking context).
- Plan migration/adoption: compatibility, deprecation, and org-wide enablement.
- Tie technical metrics to business outcomes (SLOs, cost, incident rate).

## Quick self-check
- Can I explain circuit breaking in one minute and also go deep for 10 minutes?
- Do I know circuit breaking failure modes, mitigations, and rollback?
- What metric proves circuit breaking is healthy?
- When would I NOT use circuit breaking?
