# Jobs

> **Jobs** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Job runs one or more pods to completion — guaranteed to finish successfully (or fail after bounded retries), unlike Deployments which run long-lived services.

## Why you care
Batch tasks (migrations, ETL, report generation) need completion tracking, parallelism, and retries — semantics a Deployment doesn't provide.

## How it works
1. Specify `completions` (how many successful pods), `parallelism` (max concurrent pods), `backoffLimit` (retries before failing), `activeDeadlineSeconds` (timeout).
2. Job controller creates pods until `completions` succeed.
3. `ttlSecondsAfterFinished` auto-cleans finished Jobs; `suspend` pauses a Job (e.g. for CronJob concurrency control).
4. `restartPolicy: OnFailure` or `Never` (not `Always`).
5. Pod failure policies (`indexed` mode with completion indexes for parallel sharded work).

## Picture the flow
```text
Job (completions: 4, parallelism: 2) -> runs 2 pods at a time -> 4 successes -> Job Complete
   failed pod -> retry up to backoffLimit -> else Job Failed
```

## A concrete example
A DB migration Job runs once (`completions: 1`, `backoffLimit: 3`, `activeDeadlineSeconds: 600`) before a Deployment rollout; if it fails, the pipeline halts.

## Common mistakes
- Using `restartPolicy: Always` (Job never completes).
- No `activeDeadlineSeconds` or `backoffLimit` (stuck/retrying forever).
- Non-idempotent batch work retried on pod failure (duplicate side effects); left-behind finished Jobs consuming etcd/API history.

## What to watch (metrics)
- Job completion/failure rate, active pods vs parallelism, time to complete, retry count, stale Jobs.

## 30-second interview answer
"A Job runs pods to completion using `completions`, `parallelism`, `backoffLimit`, and `activeDeadlineSeconds`, with `restartPolicy: OnFailure/Never` and `ttlSecondsAfterFinished` cleanup; I make batch work idempotent and bound retries/timeouts."
