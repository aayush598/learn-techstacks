# TLS and SSL

> **TLS and SSL** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
TLS (Transport Layer Security) encrypts traffic, verifies server identity via certificates, and protects integrity. SSL is the deprecated predecessor; modern systems use TLS 1.2/1.3.

## Why you care (senior lens)
Without TLS, credentials and data can be read or altered. In microservices, TLS is needed at edge and often internally (mTLS/service mesh). Cert expiry, weak ciphers, or trust misconfig cause major outages.

## How it works, step by step
1. ClientHello: supported versions/ciphers, SNI, ALPN.
2. ServerHello: chosen cipher, cert chain.
3. Client verifies cert chain against trusted CAs and hostname/SAN.
4. Key exchange establishes shared secrets (ECDHE gives forward secrecy).
5. Handshake completes; encrypted application data flows.
6. TLS 1.3 reduces round trips and removes weak options.

## Picture the flow
```mermaid
flowchart TD
  N577d706882["Client"]
  N6c5314b7ac["ClientHello (SNI=api.internal, ALPN=h2)"]
  N9aa1b03934["Server"]
  N1120eb5047["cert for api.internal + key exchange"]
  N5f45508ef7["Client validates CA + hostname + expiry"]
  Ncf9da3fbdf["Keys derived"]
  N70f2c71a19["encrypted HTTP/2 request/response"]
  N577d706882 --> N6c5314b7ac
  N6c5314b7ac --> N9aa1b03934
  N9aa1b03934 --> N1120eb5047
  N1120eb5047 --> N5f45508ef7
  N5f45508ef7 --> Ncf9da3fbdf
  Ncf9da3fbdf --> N70f2c71a19
```

## A concrete example
An internal API cert expired at midnight; all callers got TLS handshake errors. Monitoring only checked HTTP 200, not cert expiry. Fix: alert 30/14/7 days before expiry, automate rotation (ACM/cert-manager), and test chain/SAN in CI.

## Design decisions and trade-offs
- Use TLS 1.2+ (prefer 1.3), strong ciphers, automated rotation.
- Validate hostname/SAN; never disable verification in prod.
- Use mTLS for service-to-service identity when needed.
- Terminate TLS at trusted boundaries and re-encrypt internally as required.

## Common mistakes (and how to avoid them)
- Expired certs/no rotation automation.
- Disabled cert verification in code ('temporary').
- Missing intermediate cert chain.
- Weak legacy protocols/ciphers left enabled.
- SNI mismatch for multi-host endpoints.

## Production checklist
- Define SLOs/alerts for tls and ssl signals (latency, errors, saturation).
- Add runbook: detect -> confirm -> mitigate -> rollback.
- Test failure modes in staging (loss, latency, bad config, restart).
- Capacity plan: limits, headroom, and autoscaling/pool sizing.
- Document ownership and escalation path.

## What to watch (metrics)
- TLS handshake errors/failures by reason.
- Cert expiry days remaining.
- Handshake latency.
- Protocol/cipher distribution.

## Senior-level interview answer
"TLS provides confidentiality, integrity, and authentication. I enforce modern versions, automate cert lifecycle, monitor expiry/handshake failures, and use SNI/ALPN correctly. Senior-level concern is lifecycle and blast radius: cert rotation should be boring, observable, and rollback-safe."

## Quick self-check
- Can I draw the tls and ssl path end-to-end from memory?
- Do I know the top 3 failure symptoms and their metrics?
- Do I know the safe default and when to override it?
- Can I explain one trade-off in one sentence?
