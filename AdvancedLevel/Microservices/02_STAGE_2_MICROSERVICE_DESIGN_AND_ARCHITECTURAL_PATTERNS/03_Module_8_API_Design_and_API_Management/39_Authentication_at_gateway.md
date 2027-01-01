# Authentication at gateway

> **Authentication at gateway** · Module 8 — API Design and API Management

## The idea in plain words
Authentication at the gateway validates *who* the caller is (JWT signature, OAuth2 token, API key, mTLS cert) at the edge before forwarding the request, so backend services don't each re-implement token verification.

## Why you care
Centralizing AuthN removes duplicated crypto/token logic from dozens of services, rejects unauthenticated traffic early (saving backend load), and gives one place to enforce token standards and rotation.

## How it works, step by step
1. Client sends `Authorization: Bearer <JWT>` or `X-API-Key` or presents an mTLS cert.
2. Gateway verifies signature, expiry (`exp`), issuer (`iss`), audience (`aud`), and revocation/JWKS cache.
3. It extracts identity claims (user/tenant ID) and passes them to the backend in trusted headers (e.g. `X-User-ID`), stripping any client-supplied forgeries.
4. Invalid/missing credentials are rejected with `401 Unauthorized`.
5. Authorization (what the identity may do) can happen here for coarse rules or downstream for fine-grained domain rules.

## Picture the flow
```text
Client + Bearer JWT -> Gateway verifies via JWKS (sig, exp, iss, aud)
   -> strip spoofed X-User-* headers, set trusted identity headers -> Upstream
   -> invalid? 401 before touching backend
```

## A concrete example
Envoy/JWT authenticates a bearer token, checks it wasn't revoked, and forwards `X-User-ID: u_42` to the orders service, which trusts only the gateway's header.

## Common mistakes
- Trusting client-supplied `X-User-ID` without stripping/overwriting at the edge (privilege escalation).
- Skipping `aud`/`iss` checks (token from another app accepted).
- Never refreshing JWKS keys or honoring token revocation/expiry properly.

## What to watch (metrics)
- 401 rate, JWT validation latency, JWKS refresh failures, spoofed-header rejection count.

## 30-second interview answer
"I do coarse authentication at the gateway — verifying JWT signature, expiry, issuer, and audience via JWKS — then strip client identity headers and set trusted ones. Fine-grained authorization usually stays with the service; the critical rule is never trust unstripped client headers."
