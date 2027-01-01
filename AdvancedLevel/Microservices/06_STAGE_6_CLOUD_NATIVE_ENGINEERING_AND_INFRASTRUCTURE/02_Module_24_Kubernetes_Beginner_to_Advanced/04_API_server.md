# API server

> **API server** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
The kube-apiserver is the single front door to the cluster: every client (kubectl, controllers, nodes) reads and writes cluster state through its REST API, which authenticates, authorizes, validates, and persists objects to etcd.

## Why you care
It's the central hub of Kubernetes — its availability, scalability, and security govern the whole cluster. All watch/reconciliation flows pass through it.

## What it does
1. **AuthN:** certificates, bearer tokens, OIDC, service account tokens.
2. **AuthZ:** RBAC (roles/bindings), ABAC, Node authorizer.
3. **Admission:** mutating then validating admission webhooks (inject sidecars, enforce policy, reject invalid objects).
4. **Validation & defaulting:** schema validation against OpenAPI, default field values.
5. **Persistence:** reads/writes objects to etcd; serves **watch** streams so controllers see changes.
6. **Rate limiting / priority & fairness:** protects itself under load.

## Picture the flow
```text
kubectl / controller / kubelet -> AuthN -> AuthZ -> Admission (mutate -> validate)
   -> validate/default -> etcd -> watch events back to controllers
```

## A concrete example
`kubectl apply -f deploy.yaml` sends a POST/PATCH; the API server authenticates your cert, checks RBAC, runs admission (e.g. injects Envoy sidecar, rejects privileged pods), validates the schema, and writes to etcd.

## Common mistakes
- Exposing the API server publicly with weak auth/RBAC (cluster takeover).
- Overloading it with high-cardinality watches or chatty controllers (watch cache misses, 5xx).
- Single replica (run 3+ behind an LB for HA).

## What to watch (metrics)
- Request latency (p99), 4xx/5xx rate, watch count & cache misses, etcd request latency, admission webhook latency.

## 30-second interview answer
"kube-apiserver is the authenticated, RBAC-protected REST front door that validates, defaults, runs admission webhooks, persists objects to etcd, and streams watch events to controllers; I run it HA (3+), secure RBAC, and watch latency/watch-cache health."
