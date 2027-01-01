# CronJobs

> **Jobs** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A CronJob creates Jobs on a recurring schedule (cron syntax), for periodic tasks like backups, report generation, and cleanup.

## Why you care
It automates scheduled batch work inside the cluster with built-in history limits, concurrency control, and suspension — no external cron server needed.

## How it works
1. `schedule: "0 2 * * *"` (5-field cron, uses controller-manager's timezone or `timeZone` field).
2. Each trigger creates a Job from `jobTemplate`.
3. `concurrencyPolicy`: `Allow` (default), `Forbid` (skip if previous running), `Replace` (kill previous).
4. `successfulJobsHistoryLimit` / `failedJobsHistoryLimit` bound retained Jobs.
5. `startingDeadlineSeconds` skips a run if the controller was down too long; `suspend: true` pauses.

## Picture the flow
```text
Schedule 02:00 -> CronJob controller -> creates Job -> Job creates Pod -> completes
   concurrencyPolicy prevents overlaps; history limits prune old Jobs
```

## A concrete example
`schedule: "0 3 * * *"`, `concurrencyPolicy: Forbid`, `successfulJobsHistoryLimit: 3` runs a nightly DB backup Job, skipping a run if the prior backup is still going.

## Common mistakes
- `concurrencyPolicy: Allow` on slow/non-idempotent tasks → overlapping runs corrupting data.
- No history limits → accumulated Jobs/pods bloat etcd and API server.
- Assuming exact-second execution (cron triggers can be delayed; avoid tight timing assumptions).

## What to watch (metrics)
- Missed/late scheduled runs, active Jobs overlap, Job failure rate, retained Job count.

## 30-second interview answer
"CronJobs create Jobs on a cron schedule with `concurrencyPolicy` (Allow/Forbid/Replace), `startingDeadlineSeconds`, and history limits; I use `Forbid` plus idempotent tasks to avoid overlapping runs and always prune history."
