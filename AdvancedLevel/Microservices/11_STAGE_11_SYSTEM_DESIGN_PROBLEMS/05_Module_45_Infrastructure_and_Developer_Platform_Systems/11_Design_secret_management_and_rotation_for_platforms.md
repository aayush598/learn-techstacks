# Design secret management and rotation for platforms

> **Design secret management and rotation for platforms** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Secret management centralizes the storage, distribution, rotation, and revocation of sensitive credentials (API keys, DB passwords, TLS certificates, service account tokens) across a platform, replacing hard‑coded values and environment‑file hacks with a secure, auditable workflow.

## Why you care
Hard‑coded or baked‑in secrets are a leading cause of breaches; a centralized secret store with rotation, access controls, and audit logging reduces risk, enables compliance, and keeps platforms agnostic of where secrets originate.

## Core components
1. **Secret store:** encrypted at rest (KMS‑backed), accessed via short‑lived tokens or mTLS; options include HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, or an internal encrypted KV store.
2. **Secret rotation:** automated rotation schedules (e.g., every 30 days) or on‑demand rotation triggered by policy; rotated secrets are re‑distributed to all consumers via SDKs or service mesh sidecars.
3. **Access control:** RBAC scoped to services/namespaces; least‑privilege IAM policies; audit logs of every read/secrets rotation.
4. **Secret injection:** inject secrets into workloads as environment variables, mounted files, or Kubernetes service‑account tokens; rotate without pod restart via dynamic secret injection.
5. **Secret lifecycle:** create → version → use → rotate → retire → destroy; each stage has an ownership tag and retention policy.

## Picture the flow
```text
External secret (AWS Secrets Manager) → Vault / internal KV → SDK fetches short‑lived secret → service uses secret → rotation event → new secret distributed → old secret retired
```

## A concrete example
A platform uses HashiCorp Vault with AppRole authentication; each microservice authenticates once at startup, receives a 1‑hour TTL secret for its DB password; after 55 min, the SDK silently fetches the rotated secret; the old password is marked retired after 24 h.

## Common mistakes
- Storing secrets in Git, Docker images, or plain environment variables.
- Rotating secrets without a distribution mechanism (services still use old secrets).
- Granting broad RBAC; every service can read any secret.

## What to watch (metrics)
- Secret rotation success rate, time‑to‑rotate, audit‑log coverage, secret‑access error rates, rotation‑induced incidents.

## 30-second interview answer
"Centralized secret management with encrypted at‑rest storage, RBAC, automated rotation, and short‑lived injection; I avoid baking secrets into images or env files, enforce RBAC per service, and rotate secrets on a schedule with automatic distribution."
