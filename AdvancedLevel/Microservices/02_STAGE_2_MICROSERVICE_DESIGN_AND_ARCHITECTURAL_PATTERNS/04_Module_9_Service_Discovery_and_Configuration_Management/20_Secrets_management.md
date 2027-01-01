# Secrets management

> **Secrets management** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Secrets management securely stores, distributes, and rotates sensitive credentials ( passwords, API keys, certs, tokens) so they never live in code, git, images, or plain config files.

## Why you care
Leaked credentials are a top breach vector. A dedicated secrets manager gives encryption at rest, least-privilege access, audit logs, short-lived dynamic credentials, and rotation without redeploying apps.

## How it works, step by step
1. Store secrets encrypted in a manager (Vault, AWS/GCP/Azure Secrets Manager, KMS-backed store).
2. Grant access via workload identity (IAM role, Kubernetes ServiceAccount, SPIFFE) — not static secrets.
3. Deliver at runtime via API, sidecar, projected volume, or init container; keep in memory, never log.
4. Rotate regularly or issue **dynamic short-lived credentials** (e.g. DB leases).
5. Audit every read and revoke instantly on compromise.

## Picture the flow
```text
Workload identity -> Secrets Manager (authZ + audit + decrypt/KMS)
   -> inject at runtime (memory / projected file) -> short-lived rotation
```

## A concrete example
A pod with a Kubernetes ServiceAccount fetches a 1-hour dynamic PostgreSQL credential from Vault; the lease auto-renews and no DB password exists in the image or git.

## Common mistakes
- Committing secrets to git or baking them into container images/env files.
- Long-lived static credentials with no rotation or revocation path.
- Logging secret values or leaking them into error messages/traces.

## What to watch (metrics)
- Secret age/rotation coverage, dynamic vs static credential ratio, unauthorized-access alerts, secret-in-code scan findings.

## 30-second interview answer
"Secrets management keeps credentials encrypted in a dedicated store, accessed via workload identity with audit and short-lived dynamic leases, injected at runtime and rotated without redeploys. Never store secrets in git, images, or plain config."
