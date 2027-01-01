# HTTPS

> **HTTPS** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
HTTPS is HTTP over TLS: it encrypts the request and response so outsiders cannot read or tamper with them, and authenticates the server (and optionally the client) using certificates.

## Why you care
Every external API, login, and payment must use HTTPS. It protects confidentiality, integrity, and identity — but misconfigured TLS or expired certificates cause outages that look like network failures.

## How it works, step by step
1. Client connects to port 443 and starts a TLS handshake.
2. Server presents its certificate (signed by a trusted Certificate Authority) for the domain.
3. Client verifies the chain, hostname, and expiry, then agrees on session keys.
4. HTTP messages are encrypted with symmetric keys using AEAD ciphers (e.g. AES-GCM, ChaCha20).
5. Certificate pinning or mTLS can add extra identity checks.

## Picture the flow
```text
TCP -> TLS handshake (cert verify, key exchange) -> encrypted HTTP
   -> confidentiality + integrity + server authentication
```

## A concrete example
A browser visiting `https://shop.com` checks that the cert matches `shop.com`, chains to a trusted CA, and is unexpired; only then does it send the encrypted request.

## Common mistakes
- Letting certificates expire (the most common TLS outage).
- Serving HTTP on 443 or mixing active content over plain HTTP (mixed-content blocks).
- Disabling certificate verification in clients "to make it work".

## What to watch (metrics)
- Certificate expiry countdown, TLS handshake failures, TLS version/cipher distribution, HSTS compliance.

## 30-second interview answer
"HTTPS is HTTP carried inside TLS, giving encryption, integrity, and server authentication via CA-signed certificates. I monitor certificate expiry, enforce TLS 1.2+, use HSTS, and never disable verification to mask errors."
