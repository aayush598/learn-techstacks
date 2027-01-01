# Registry management

> **Container security** · Module 23 — Docker and Containerization

## The idea in plain words
An image registry stores, distributes, and governs OCI images — handling authentication, access control, tagging/immutability, replication, scanning, and retention.

## Why you care
The registry is the supply-chain hub between build and deploy. Poor governance (public write access, mutable `latest`, no retention) leads to tampering, bloat, and unreliable deploys.

## Registry capabilities
1. **Storage & distribution:** OCI-compliant push/pull with layer deduplication, CDN/mirroring for fast pulls.
2. **AuthN/Z:** IAM/RBAC per repository, scanner tokens, pull-through caches.
3. **Immutability & tags:** digest pinning, tag-immutability policies, `latest` restrictions.
4. **Lifecycle:** retention/expiration policies, garbage collection, vulnerability scanning.
5. **Replication:** multi-region mirrors for resilience and local pull speed.
6. **Options:** Docker Hub, ECR, GAR, ACR, Harbor (self-hosted with policies/scanning).

## Picture the flow
```text
CI push -> Registry (authN/Z, scan, sign, immutable tags) -> replicate to regions
   -> nodes pull by digest (<- pull-through cache) -> deploy admission verifies
```

## A concrete example
ECR with immutable tags and scan-on-push, replicated to two regions; production Deployments reference `app@sha256:...` and Kyverno blocks images failing the scan or signature check.

## Common mistakes
- Allowing broad write access or using a public registry for internal images.
- Relying on mutable tags for production deploys (no digest pinning/immutability).
- No retention policy → unbounded storage cost and stale, vulnerable images.

## What to watch (metrics)
- Pull latency/success rate, storage growth, scan/signature compliance %, unauthorized-access attempts.

## 30-second interview answer
"An OCI registry governs image storage and distribution with IAM/RBAC, immutable tags/digest pinning, scanning/signing, replication, and retention. I lock down write access, enforce immutability, pin by digest in prod, and replicate for fast, resilient pulls."
