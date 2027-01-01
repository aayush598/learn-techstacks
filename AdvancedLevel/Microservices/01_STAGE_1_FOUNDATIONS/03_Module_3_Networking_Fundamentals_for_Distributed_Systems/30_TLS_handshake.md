# TLS handshake

> **TLS handshake** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
The TLS handshake is the negotiation at the start of a secure connection where client and server authenticate, agree on algorithms, and derive shared encryption keys before any HTTP data is sent.

## Why you care
It costs 1 RTT in TLS 1.3 (2 RTT in TLS 1.2) and is a common source of latency and compatibility failures. Understanding it helps you tune session resumption and debug handshake errors.

## How it works, step by step (TLS 1.3)
1. **ClientHello:** offers TLS versions, cipher suites, key shares, and SNI (server name).
2. **ServerHello + Certificate + Finished:** server picks parameters, sends its certificate, proves key possession; everything after ServerHello is encrypted.
3. **Client verifies** the certificate chain/hostname, completes key exchange, sends Finished.
4. Encrypted application data (HTTP) now flows with AEAD symmetric ciphers.
5. **Session resumption / PSK** lets a returning client skip full certificate exchange (1-RTT or 0-RTT).

## Picture the flow
```text
ClientHello (SNI, key share) -> ServerHello + Cert (encrypted) -> Finished
   -> 1 RTT -> application data (AES-GCM / ChaCha20-Poly1305)
```

## A concrete example
A client with 100 ms RTT to a server pays ~100 ms for a fresh TLS 1.3 handshake; session tickets or connection reuse drop that to ~0 ms on subsequent requests.

## Common mistakes
- Allowing obsolete TLS 1.0/1.1 or weak ciphers for legacy compatibility.
- Ignoring SNI when hosting multiple certs on one IP.
- Using 0-RTT for non-idempotent requests (replay vulnerability).

## What to watch (metrics)
- Handshake duration, full vs resumed handshake ratio, TLS alert errors, protocol/cipher versions.

## 30-second interview answer
"TLS 1.3 negotiates versions/ciphers, authenticates the server via certificate, and derives symmetric keys in 1 RTT (0-RTT with resumption); TLS 1.2 takes 2 RTT. I keep TLS 1.2+, enable session resumption, and restrict 0-RTT to idempotent requests."
