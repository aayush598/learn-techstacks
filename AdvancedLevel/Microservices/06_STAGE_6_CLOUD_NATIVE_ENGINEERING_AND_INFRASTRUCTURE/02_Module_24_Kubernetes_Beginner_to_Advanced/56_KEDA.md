# KEDA

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
KEDA (Kubernetes Event‑Driven Autoscaling) extends the Horizontal Pod Autoscaler by scaling workloads based on arbitrary event sources — message queue length, cloud queue length, cron expressions, Prometheus metrics, or any custom metric — so pods scale to zero when there is no work.

## Why you care
Traditional HPA relies on custom metrics or CPU/memory usage; KEDA enables true event‑driven architectures — scale to zero at night, scale instantly when a message arrives, and pay only for compute when work exists.

## How it works
1. **ScaledObject:** a CRD defining the workload, min/replica count, and one or more `triggers`.
2. **Triggers:** each points to an event source (Kafka topic lag, SQS queue depth, Redis size, Prometheus query, HTTP endpoint, cron schedule).
3. **ScaledController:** watches the event source, calculates desired replica count, and updates the HPA status (which then scales the Deployment/StatefulSet).
4. **Scale‑to‑zero:** if all triggers report zero, the HPA scales the workload to 0 replicas; on new events, it scales back up.

## Picture the flow
```text
ScaledObject (trigger: Kafka topic lag) -> KEDA controller reads lag -> HPA desiredReplicas updated -> Deployment scaled
   (0 replicas at night, 3 replicas during business hours, scale‑to‑zero when lag clears)
```

## A concrete example
A Kafka‑consumer job scaled with KEDA: min 1, max 10; trigger is `topic lag > 1000` messages; when lag drops below 100, the workload scales to 1 replica; when lag spikes, it auto‑scales up to 10.

## Common mistakes
- Not setting appropriate `authenticationRef` for the event source (KEDA can't read the queue).
- Too aggressive scale‑up/down thresholds (flapping) — tune `cooldownPeriod` and `policy`.
- Forgetting that scale‑to‑zero means no pods running; state must be externalized (database, cache).

## What to watch (metrics)
- ScaledObject trigger lag, desired vs actual replica count, scale‑up/down latency, cooldown period effectiveness, cost (replicas × time).

## 30-second interview answer
"KEDA extends HPA with event‑driven triggers (Kafka, SQS, Prometheus, HTTP, cron) so workloads can scale to zero when idle and auto‑scale on demand; I configure triggers with appropriate cooldowns and external authentication, and ensure state is stored externally."
