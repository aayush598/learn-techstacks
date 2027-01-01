# Failback

> **Failback** · Module 20 — Fault Tolerance Patterns

## The idea in plain words
Failback is the controlled return of traffic to the primary/preferred system after a failure is resolved and the failover standby is no longer needed.

## Why you care
Failover gets you through the incident; failback is the often-risky second step. Rushing it — or forgetting to sync state back — can cause a second outage or data loss right after recovery.

## How it works, step by step
1. Confirm the primary is fully healthy, caught up on replication, and stable (not just briefly up).
2. Reconcile/sync any writes that happened on the standby during failover (avoid data loss).
3. Drain traffic gradually (or switch at a safe boundary) back to the primary.
4. Fence/demote the standby cleanly and restore normal replication topology.
5. Verify metrics and keep a rollback path until stable.

## Picture the flow
```text
Primary recovered + synced -> shift traffic back (controlled) -> demote standby
   -> verify SLIs -> normal topology (keep rollback ready)
```

## A concrete example
After an AZ outage, the primary DB comes back; operators verify replication lag ≈ 0, reconcile writes, and shift the connection pool back during low traffic.

## Common mistakes
- Automatic immediate failback while the primary is still flaky (ping-pong outages).
- Failback before state written on the standby is replicated back (silent data loss).
- No planned window or monitoring for the switch-back.

## What to watch (metrics)
- Replication lag before switch, failback-induced errors, data-reconciliation diffs, ping-pong count.

## 30-second interview answer
"Failback returns traffic to the recovered primary only after health and replication catch-up are confirmed, reconciling writes made during failover and switching back in a controlled, monitored way — because a rushed failback can cause a second outage or data loss."
