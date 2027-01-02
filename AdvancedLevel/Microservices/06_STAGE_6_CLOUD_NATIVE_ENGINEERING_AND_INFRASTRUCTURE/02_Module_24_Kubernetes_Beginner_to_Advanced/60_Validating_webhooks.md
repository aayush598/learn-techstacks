# Validating webhooks

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Validating Webhook is an HTTP callback that the API server calls after authentication/authorization and before persistence, but its purpose is to **validate** the admission object and optionally reject it, rather than modify it.

## Why you care
They enforce custom constraints, policy compliance, or schema validation — e.g., forbid pods without resource requests, require specific labels, limit CIDR ranges, or prevent destructive operations.

## How it works
1. **Webhook configuration:** similar to mutating webhooks, defines URL, CA, rules.
2. **Admission review:** API server sends the object to the webhook.
3. **Admission review response:** returns `allowed: true/false` plus an optional `status` detail (e.g., reason, messages). No patch is applied.
4. **Decision:** if any validating webhook returns `allowed: false`, the create/patch is rejected and an error is returned to the user.

## Picture the flow
```text
User: kubectl create -f risky-pod.yaml -> API Server -> AdmissionReview -> Validating Webhook (reject missing resources) -> request denied -> error to user
```

## A concrete example
A validating webhook rejects any Pod that does not have `resources.requests.cpu` set, forcing all workloads to declare their resource needs.

## Common mistakes
- Webhook logic is too slow (>10 s) → API server timeout and request failure.
- Returning `status.detail` that is too verbose or confusing for users.
- Forgetting `allowed: false` when the validation fails; the object is simply not created.

## What to watch (metrics)
- Webhook latency/p99, validation rejection count, rejection reasons, webhook crash loops, impact on CI/CD pipelines.

## 30-second interview answer
"A Validating Webhook intercepts create/patch requests and can reject them based on custom policies (missing resources, label requirements, CIDR limits); it returns `allowed: false` with a reason, preventing the object from being stored in etcd; I keep validations fast and provide clear error messages."
