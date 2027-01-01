# API keys

> **API keys** · Module 8 — API Design and API Management

## The idea in plain words
An API key is a secret token a client presents to identify itself to an API, usually in an `X-API-Key` header or `Authorization` header. It is simpler than OAuth but typically identifies an application, not an end user.

## Why you care
API keys are the most common way to authenticate partners, scripts, and server-to-server clients, and the basis for per-key rate limits, quotas, analytics, and revocation.

## How it works, step by step
1. Gateway/portal issues a random, high-entropy key, storing only a **hash** (never plaintext).
2. Client sends the key on each request (header preferred over query string, which leaks into logs).
3. Gateway hashes the presented key, looks it up, checks active/expiry/scopes/tenant.
4. It applies per-key rate limits and attributes analytics, then forwards with trusted identity headers.
5. Keys can be rotated (overlap old+new) and revoked instantly.

## Picture the flow
```text
Client X-API-Key -> Gateway hashes + lookup (active? scopes? quota?)
   -> allow + attach tenant_id | reject 401
```

## A concrete example
A partner gets key `pk_live_...` with scope `orders:read` and a 100 rpm quota; when leaked, the team revokes it and issues a new one without touching other partners.

## Common mistakes
- Storing plaintext keys in the database.
- Accepting keys in URL query params (leaks via logs, history, referrers).
- Using an API key as proof of a human user's identity (use OAuth/OIDC for that).
- No rotation or revocation mechanism.

## What to watch (metrics)
- Invalid-key 401 rate, per-key quota usage, key age/rotation coverage, leaked-key incidents.

## 30-second interview answer
"API keys identify an application for auth, quotas, and analytics. I issue high-entropy keys, store only hashes, pass them in headers not query strings, scope and rate-limit per key, and support rotation and instant revocation. For end-user identity I use OAuth/OIDC instead."
