# mTLS

> **mTLS** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
mTLS (mutual TLS) is TLS where both client and server present certificates and verify each other. It provides encrypted transport plus strong workload identity on both sides.

## Why you care (senior lens)
In zero-trust microservices, mTLS ensures only authenticated services can communicate. It prevents spoofing and plaintext internal traffic, but requires cert lifecycle management.

## How it works, step by step
1. Both sides have certs/keys issued by trusted CA (often mesh CA).
2. Client connects; server presents cert; client verifies.
3. Client presents cert; server verifies (mutual).
4. Identities (SPIFFE/SAN) extracted from cert.
5. Policy checks identity before allowing request.
6. Certs rotate automatically before expiry.

## Picture the flow
```mermaid
flowchart TD
  Na4d6ad4d12["orders-svc (cert id=spiffe://cluster/ns/default/sa/orders)"]
  N725e3e8b04["mTLS handshake"]
  Nd994759a22["payments-svc verifies orders identity"]
  N3b952a565f["payments-svc cert verified by orders too"]
  Nc04d9c830a["Policy: only orders identity may call /charge"]
  Na4d6ad4d12 --> N725e3e8b04
  N725e3e8b04 --> Nd994759a22
  Nd994759a22 --> N3b952a565f
  N3b952a565f --> Nc04d9c830a
```

## A concrete example
A mesh enabled mTLS in permissive mode, fixed missing certs, then switched to strict mode. One legacy job lacked sidecar/cert and was blocked; they onboarded it with proper identity. Lateral movement risk dropped significantly.

## Design decisions and trade-offs
- Automate cert issuance/rotation (mesh/cert-manager).
- Use short-lived certs.
- Move from permissive to strict carefully.
- Authorize by identity, not just transport encryption.

## Common mistakes (and how to avoid them)
- Manual cert rotation causing expiry outages.
- Strict mode rollout without inventory of callers.
- Trusting mTLS without authz policy.
- Weak CA/private key protection.

## Production checklist
- Define SLOs/alerts for mtls signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- mTLS handshake success/failure reasons.
- Cert expiry/rotation health.
- Requests by authenticated identity.
- Policy deny counts.

## Senior-level interview answer
"mTLS authenticates both ends of a connection with certificates. I use it for service identity and encrypted east-west traffic, with automated short-lived cert rotation and identity-based authz. Senior engineers roll out in permissive-then-strict phases with full observability."

## Quick self-check
- Can I draw the mtls path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
