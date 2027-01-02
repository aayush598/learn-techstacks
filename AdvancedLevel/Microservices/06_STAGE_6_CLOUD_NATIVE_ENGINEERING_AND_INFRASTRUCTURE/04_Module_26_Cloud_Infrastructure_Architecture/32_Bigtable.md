# Bigtable

> **Bigtable** · Module 26 — Cloud Infrastructure Architecture

## The idea in plain words
Bigtable is a cloud infrastructure architecture concept that shapes how systems behave under real load, failures, and change. At senior/staff/principal level, you care about the mechanism, the failure modes, the trade-offs, and how to operate it safely.

## Why you care (senior lens)
In production, bigtable decisions show up as latency, outages, security gaps, cost, or developer friction. Strong engineers can explain not just "what it is" but "when to use it, when not to, what breaks, and what signals to watch."

## How it works, step by step
1. Define the problem bigtable solves and the boundary where it applies.
2. Understand the core mechanism and data/control flow for bigtable.
3. Identify critical dependencies, state, and invariants around bigtable.
4. Model failure modes for bigtable: overload, bad config, partial failure, stale state, and dependency outage.
5. Choose safe defaults, limits, rollout strategy, and rollback path for bigtable.
6. Instrument bigtable so you can prove health and debug quickly.

## Picture the flow
```mermaid
flowchart TD
  N24af4f4b7a["Input/change/request"]
  N5918f6c797["bigtable decision point"]
  N6ae6a23569["apply policy/mechanism"]
  N3e7b92e2b9["success path + telemetry"]
  N8e71e4c200["failure path: detect"]
  Nc58ff5e3a3["contain"]
  N4ccb1142eb["fallback"]
  Nd4fe2da9ce["recover"]
  N24af4f4b7a --> N5918f6c797
  N5918f6c797 --> N6ae6a23569
  N6ae6a23569 --> N3e7b92e2b9
  N3e7b92e2b9 --> N8e71e4c200
  N8e71e4c200 --> Nc58ff5e3a3
  Nc58ff5e3a3 --> N4ccb1142eb
  N4ccb1142eb --> Nd4fe2da9ce
```

## A concrete example
A platform team introduced bigtable to solve a recurring production issue. They defined clear config, safe defaults, and metrics. During an incident, the team used dashboards and logs to see whether bigtable was behaving as designed, rolled back a bad change, and protected the critical user path.

## Design decisions and trade-offs
- Correctness vs availability for bigtable: stricter guarantees can reduce availability or increase latency.
- Simplicity vs power: richer behavior helps edge cases but increases operational burden (bigtable context).
- Cost vs resilience: extra redundancy/capacity improves safety but costs more.
- Speed of delivery vs governance: guardrails prevent incidents but add process.

## Common mistakes (and how to avoid them)
- Using bigtable without clear SLOs, limits, or ownership.
- No rollout/rollback plan for bigtable config or behavior changes.
- Ignoring bigtable failure modes and only testing the happy path.
- Missing telemetry for bigtable, making incidents guesswork.
- Over-engineering bigtable when a simpler mechanism would work.

## Production checklist
- Clear owner, runbook, and escalation path for bigtable.
- Safe defaults, limits, and tested rollback for bigtable.
- Metrics, logs, traces, and alerts for bigtable normal and failure states.
- Capacity/load test and failure-injection test for bigtable.
- Documented trade-offs and "when not to use bigtable".

## What to watch (metrics)
- Latency (p50/p95/p99), error rate, saturation, and throughput related to bigtable.
- Change failure rate and rollback frequency for bigtable.
- Resource/cost footprint and noisy-neighbor signals around bigtable.
- Signal of degraded dependency or stale state related to bigtable.

## Senior-level interview answer
"Bigtable is about controlling behavior at a specific system boundary. I'd explain the mechanism, then discuss failure modes, safe defaults, and observability. At senior/staff level I focus on blast radius, trade-offs, rollout safety, and how to keep the system debuggable under pressure."

## Principal-level depth (signals & strategy)
- Define invariants and non-goals so teams don't misuse bigtable.
- Make the safe path the default path; dangerous options require explicit intent (bigtable context).
- Plan migration/adoption: compatibility, deprecation, and org-wide enablement.
- Tie technical metrics to business outcomes (SLOs, cost, incident rate).

## Quick self-check
- Can I explain bigtable in one minute and also go deep for 10 minutes?
- Do I know bigtable failure modes, mitigations, and rollback?
- What metric proves bigtable is healthy?
- When would I NOT use bigtable?
