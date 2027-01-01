# Failure simulation

> **Chaos engineering** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Failure simulation recreates realistic failure scenarios — in tests, game days, or staging/production — to rehearse the system's and the team's response end to end.

## Why you care
Injecting a single fault tests code; simulating a full scenario (AZ loss, cascading retry storm, DB failover) tests the whole socio-technical system: detection, alerting, runbooks, failover, and human response.

## Simulation approaches
1. **Game days:** scheduled exercises where a team simulates an incident and practices detection, mitigation, and communication.
2. **Staging replicas:** replay production-like load into a staging env and fail components.
3. **Production chaos with guardrails:** bounded real faults with automatic abort on SLI breach.
4. **Tabletop / DR drills:** walk through region-failover or data-loss scenarios, including failback.
5. **Load + fault combined:** test saturation beneath failure (most outages are both).

## Picture the flow
```text
Scenario + success criteria (RTO/RPO, SLI) -> simulate failure -> detect & mitigate
   -> measure time to detect/recover -> retrospective + runbook improvements
```

## A concrete example
A quarterly game day simulates losing AZ-b: verify alerts fire within 2 min, traffic drains to AZ-a/c with headroom, no 5xx spike, and DR runbook steps succeed — then rehearse failback.

## Common mistakes
- Simulating only the technical fault, ignoring alerting/roles/communication.
- No clear success criteria (RTO/RPO/SLI) so you can't tell if it passed.
- Never testing failback or the runbook itself under pressure.

## What to watch (metrics)
- Time to detect (MTTD), time to recover (MTTR), SLI impact during simulation, runbook gaps found, recurrence of same failures.

## 30-second interview answer
"Failure simulation rehearses end-to-end scenarios — AZ loss, failover, retry storms — with clear RTO/RPO/SLI criteria, testing both system resilience and team/runbook response. I measure MTTD/MTTR and fix gaps before real incidents."
