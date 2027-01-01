# Failover

> **Failover** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Failover is switching traffic automatically from a failed component to a healthy standby or replica so service continues with minimal interruption.

## Why you care
Redundancy only helps if you can switch to it fast. Failover is what turns spare capacity into actual availability when an instance, AZ, or region dies.

## How it works, step by step
1. Detect failure via health checks, heartbeats, or consensus/leases.
2. Confirm failure (avoid flapping on transient blips; use quorum/TTL).
3. Promote a standby or redirect traffic to healthy replicas (DNS, LB, VIP, leader election).
4. Fence the old primary so a split-brain can't accept writes.
5. Resume traffic; clients retry in-flight requests (idempotency matters).

## Types
- **Cold / Warm / Hot standby:** increasing readiness (and cost) → faster failover.
- **Active-active:** all replicas serve; failover is just removing the dead one (fastest).
- **Active-passive:** standby promoted on failure (slower, but simpler for stateful systems).

## Picture the flow
```text
Primary fails -> detection + fencing -> promote standby / reroute LB
   -> clients retry idempotent requests -> service resumes
```

## A concrete example
A primary DB in AZ-a dies; Raft elects a replica in AZ-b as leader, the pool reconnects, and writes resume in a few seconds with clients retrying idempotent operations.

## Common mistakes
- No fencing → split-brain with two primaries accepting conflicting writes.
- Failover slower than client timeouts (users see errors anyway).
- Unproven failover path (never tested, breaks when actually needed).

## What to watch (metrics)
- Failover time (RTO), data loss (RPO), split-brain incidents, failover success rate in drills.

## 30-second interview answer
"Failover detects a failed primary, fences it to prevent split-brain, and promotes a standby or redirects traffic to healthy replicas, with clients retrying idempotently. I favor active-active where possible and regularly drill the failover path to keep RTO below timeouts."
