# Secrets

> **Secrets** · Module 24 — Kubernetes Beginner to Advanced

## The idea in plain words
A Kubernetes Secret stores sensitive data (passwords, tokens, TLS certs) as base64-encoded key-value data, delivered to pods as env vars or files with access controlled by RBAC.

## Why you care
Secrets keep credentials out of images and manifests, but base64 is **not encryption** — you must enable encryption at rest, restrict RBAC, and consider external secret managers for real security.

## Types and usage
1. **Types:** `Opaque` (generic), `kubernetes.io/dockerconfigjson` (image pull), `kubernetes.io/tls` (cert+key), `kubernetes.io/service-account-token`.
2. **Consumption:** env vars, mounted volume (files), `imagePullSecrets`, or via `serviceAccount` projected tokens.
3. **Protection:** encryption at rest in etcd (KMS provider), RBAC (least privilege), audit logging, external-secrets operator (Vault/AWS Secrets Manager) with short-lived dynamic creds.
4. **Projected volumes:** combine secrets, ConfigMaps, and service-account tokens with automatic rotation of projected tokens.

## Picture the flow
```text
External Secrets Operator / Vault -> Kubernetes Secret (etcd encrypted via KMS)
   -> RBAC-gated Pod: volume file (rotatable) or env var (fixed at start)
```

## A concrete example
External Secrets Operator syncs a DB password from AWS Secrets Manager into a Secret; the pod mounts it as a file and reloads on rotation, while etcd encrypts it with a KMS key.

## Common mistakes
- Assuming base64 = encryption, or committing Secret YAML with real values to git (use SOPS/Sealed Secrets/external secrets instead).
- Broad `secrets get` RBAC across namespaces.
- Injecting secrets as env vars (visible in `describe pod`/crash dumps, not rotatable live) instead of files.

## What to watch (metrics)
- Encryption-at-rest enabled, secret-access audit events, external-secret sync failures, rotation age.

## 30-second interview answer
"A Secret holds base64-encoded sensitive data injected as files or env vars — but base64 isn't encryption, so I enable KMS encryption at rest, lock down RBAC, prefer mounted files for rotation, and sync short-lived credentials from an external manager via External Secrets Operator."
