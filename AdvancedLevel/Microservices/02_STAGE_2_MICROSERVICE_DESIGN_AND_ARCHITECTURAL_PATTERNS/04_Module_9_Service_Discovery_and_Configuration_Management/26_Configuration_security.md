# Configuration security

> **Configuration security** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Configuration security protects config (and the config system) from unauthorized reads, tampering, and secret leakage through encryption, access control, audit, and separation of secrets.

## Why you care
Config often contains endpoints, credentials, and sensitive switches. If attackers can read or rewrite config, they can steal secrets or redirect traffic — and a misconfigured config store is itself a high-value target.

## Controls
1. **Encryption:** TLS in transit, KMS-encryption at rest; encrypt secret values separately.
2. **Least privilege:** per-app/service identity (IAM, ServiceAccount, mTLS) scoped to its own keys.
3. **Authentication & authorization:** verify who reads/writes; require approval for prod changes.
4. **Audit & integrity:** immutable logs of every read/change, signed/versioned config.
5. **Secret separation:** secrets in a dedicated manager with short-lived leases, never in plain config.
6. **Network controls:** private endpoints, firewall/VPC restrictions on the config server.

## Picture the flow
```text
Workload identity + mTLS -> authZ (least privilege) -> encrypted config store (KMS)
   -> audit log of every access; secrets fetched from vault with short TTL
```

## A concrete example
Each service uses its SPIFFE identity to read only its own namespaced keys over mTLS; writes require PR approval, every access is audited, and DB passwords come from Vault as 1-hour leases.

## Common mistakes
- One shared admin credential for all services to fetch config.
- Storing plaintext secrets in the general config store or Git.
- Publicly reachable config endpoints with no auth or audit.

## What to watch (metrics)
- Unauthorized-access attempts, secret-exposure scan findings, audit-log coverage, TLS/KMS enforcement %.

## 30-second interview answer
"I secure config with encryption in transit and at rest, least-privilege workload identity, mTLS, audited changes, and strict separation of secrets into a vault with short-lived leases — treating the config store as a sensitive tier-0 system."
