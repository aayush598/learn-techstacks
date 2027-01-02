# Mutating webhooks

> **Cluster management** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Mutating Webhook is an HTTP callback that the API server calls after authentication/authorization but before persistence, allowing modification of the admission object (e.g., injecting default values, adding sidecars, setting resource requests) before the object is stored in etcd.

## Why you care
They enable cluster‑wide configuration without touching individual manifests: you can default images, add service account tokens, inject config, or enforce policies automatically on every create/update.

## How it works
1. **Webhook configuration:** stored in the API server; defines the URL, CA bundle, rule (operation/selector), and whether it's `admissionReviewVersions`.
2. **Admission review:** when a user creates/patches a resource, the API server sends an `AdmissionReview` request to the webhook.
3. **Admission review response:** the webhook returns `patchType: "JSONPatch"` or `JSONPatchWithAuxChange`, a `patch` payload, and `allowed: true/false`.
4. **Patch application:** if `allowed: true`, the API server applies the JSON Patch to the object before etcd persistence.
5. **Multiple webhooks:** ordered by `order` field; each can modify the object further.

## Picture the flow
```text
User: kubectl create -f pod.yaml -> API Server -> AdmissionReview -> Mutating Webhook (inject sidecar) -> patch applied -> etcd
```

## A concrete example
A mutating webhook adds `image: myrepo/app:latest` and `resources: {cpu: "100m", memory: "128Mi"}` to every Pod/Deployment, so developers don't have to repeat them.

## Common mistakes
- Webhook takes too long (>10 s) → API server timeout and request failure.
- Returning `patchType`/`patch` that is malformed → API server rejects and logs error.
- Forgetting `allowed: false` when the webhook can't fulfill the request; the object is not created/modified.

## What to watch (metrics)
- Webhook latency/p99, admission review error rate, patch application failures, webhook crash loops, ordered webhook conflict.

## 30-second interview answer
"A Mutating Webhook intercepts create/patch requests, modifies the object (inject defaults, sidecars, policies) via JSON Patch, and returns `allowed: true/false`; I keep webhooks fast (<10 s), idempotent, and test patches before deploying."
