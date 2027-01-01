# Certificates and certificate authorities

> **Certificates and certificate authorities** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
A TLS certificate is a signed ID card that binds a domain name to a public key. A Certificate Authority (CA) is the trusted organization that signs that card, so clients know the server really is who it claims to be.

## Why you care
Certificate validation is what stops man-in-the-middle attacks — and expired or untrusted certificates are a top cause of production outages and broken service-to-service TLS.

## How it works, step by step
1. You generate a private key and a CSR (Certificate Signing Request) with your domain and public key.
2. A CA verifies domain control and signs the certificate, producing a **chain** (leaf → intermediate → root).
3. Clients trust a store of root CAs and verify the chain, hostname (SAN), validity dates, and revocation (OCSP/CRL).
4. Private CA / mTLS setups use an internal CA whose root is distributed to clients.
5. Automation (ACME / Let's Encrypt / cert-manager) handles renewal before expiry.

## Picture the flow
```text
Root CA (trusted store) -> signs Intermediate CA -> signs leaf Cert (api.shop.com, pubkey)
   -> Client verifies chain + SAN + dates + revocation -> trusts pubkey
```

## A concrete example
`cert-manager` in Kubernetes renews a Let's Encrypt certificate 30 days before expiry and updates the Secret; Ingress reloads it so clients never see an expired cert.

## Common mistakes
- Using CN instead of SAN for hostname matching (modern clients require SAN).
- Shipping an incomplete chain (missing intermediate), breaking verification on some clients.
- Manual renewals with no expiry alerting.

## What to watch (metrics)
- Days to certificate expiry, chain validation failures, renewal success rate, revocation check latency.

## 30-second interview answer
"A certificate binds a domain to a public key and is signed by a CA chain rooted in a trust store; clients verify chain, SAN, dates, and revocation. I automate issuance and renewal with ACME/cert-manager and alert well before expiry."
