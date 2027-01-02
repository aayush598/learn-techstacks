# Stress testing

> **Stress testing** · Module 30 — Performance Engineering

## The idea in plain words
Stress testing is a performance engineering concept that shapes how systems behave under real load, failures, and change. At senior/staff/principal level, you care about the mechanism, the failure modes, the trade-offs, and how to operate it safely.

## Why you care (senior lens)
In production, stress testing decisions show up as latency, outages, security gaps, cost, or developer friction. Strong engineers can explain not just "what it is" but "when to use it, when not to, what breaks, and what signals to watch."

## How it works, step by step
1. Define the problem stress testing solves and the boundary where it applies.
2. Understand the core mechanism and data/control flow for stress testing.
3. Identify critical dependencies, state, and invariants around stress testing.
4. Model failure modes for stress testing: overload, bad config, partial failure, stale state, and dependency outage.
5. Choose safe defaults, limits, rollout strategy, and rollback path for stress testing.
6. Instrument stress testing so you can prove health and debug quickly.

## Picture the flow
```mermaid
flowchart TD
  N24af4f4b7a["Input/change/request"]
  Nb46a77aae8["stress testing decision point"]
  N6ae6a23569["apply policy/mechanism"]
  N3e7b92e2b9["success path + telemetry"]
  N8e71e4c200["failure path: detect"]
  Nc58ff5e3a3["contain"]
  N4ccb1142eb["fallback"]
  Nd4fe2da9ce["recover"]
  N24af4f4b7a --> Nb46a77aae8
  Nb46a77aae8 --> N6ae6a23569
  N6ae6a23569 --> N3e7b92e2b9
  N3e7b92e2b9 --> N8e71e4c200
  N8e71e4c200 --> Nc58ff5e3a3
  Nc58ff5e3a3 --> N4ccb1142eb
  N4ccb1142eb --> Nd4fe2da9ce
```

## A concrete example
A platform team introduced stress testing to solve a recurring production issue. They defined clear config, safe defaults, and metrics. During an incident, the team used dashboards and logs to see whether stress testing was behaving as designed, rolled back a bad change, and protected the critical user path.

## Design decisions and trade-offs
- Correctness vs availability for stress testing: stricter guarantees can reduce availability or increase latency.
- Simplicity vs power: richer behavior helps edge cases but increases operational burden (stress testing context).
- Cost vs resilience: extra redundancy/capacity improves safety but costs more.
- Speed of delivery vs governance: guardrails prevent incidents but add process.

## Common mistakes (and how to avoid them)
- Using stress testing without clear SLOs, limits, or ownership.
- No rollout/rollback plan for stress testing config or behavior changes.
- Ignoring stress testing failure modes and only testing the happy path.
- Missing telemetry for stress testing, making incidents guesswork.
- Over-engineering stress testing when a simpler mechanism would work.

## Production checklist
- Clear owner, runbook, and escalation path for stress testing.
- Safe defaults, limits, and tested rollback for stress testing.
- Metrics, logs, traces, and alerts for stress testing normal and failure states.
- Capacity/load test and failure-injection test for stress testing.
- Documented trade-offs and "when not to use stress testing".

## What to watch (metrics)
- Latency (p50/p95/p99), error rate, saturation, and throughput related to stress testing.
- Change failure rate and rollback frequency for stress testing.
- Resource/cost footprint and noisy-neighbor signals around stress testing.
- Signal of degraded dependency or stale state related to stress testing.

## Senior-level interview answer
"Stress testing is about controlling behavior at a specific system boundary. I'd explain the mechanism, then discuss failure modes, safe defaults, and observability. At senior/staff level I focus on blast radius, trade-offs, rollout safety, and how to keep the system debuggable under pressure."

## Principal-level depth (signals & strategy)
- Define invariants and non-goals so teams don't misuse stress testing.
- Make the safe path the default path; dangerous options require explicit intent (stress testing context).
- Plan migration/adoption: compatibility, deprecation, and org-wide enablement.
- Tie technical metrics to business outcomes (SLOs, cost, incident rate).

## Quick self-check
- Can I explain stress testing in one minute and also go deep for 10 minutes?
- Do I know stress testing failure modes, mitigations, and rollback?
- What metric proves stress testing is healthy?
- When would I NOT use stress testing?
