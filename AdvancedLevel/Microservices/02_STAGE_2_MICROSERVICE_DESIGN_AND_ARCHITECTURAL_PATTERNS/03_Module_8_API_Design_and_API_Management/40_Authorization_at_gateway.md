# Authorization at gateway

> **Authorization at gateway** · Module 8 — API Design and API Management

## The idea in plain words
Authorization at the gateway decides *what an authenticated caller is allowed to do* — checking scopes, roles, tenant boundaries, or policy — before routing the request to a backend.

## Why you care
Enforcing coarse access rules at the edge blocks unauthorized calls early and uniformly (e.g. "only `admin` may call `/admin/*`", "tenant A may not read tenant B's resources"). Fine-grained, domain-specific checks still belong in the service.

## How it works, step by step
1. Gateway first authenticates the caller (AuthN) to get verified identity + claims/scopes.
2. Evaluate policy: RBAC (roles), ABAC (attributes), OAuth scopes, or tenant ID matching.
3. Deny with `403 Forbidden` if policy fails; allow and forward with trusted identity headers.
4. For tenant isolation, compare the token's `tenant_id` with the path/body resource owner.
5. Centralize policy in a policy engine (OPA/Rego, Cedar) when rules grow complex.

## Picture the flow
```text
AuthN -> identity + scopes -> Policy check (role/scope/tenant)
   -> allow: forward to service | deny: 403 (never reaches backend)
```

## A concrete example
A token with scope `orders:read` can call `GET /orders` but gets `403` on `POST /orders` (needs `orders:write`); a tenant token for `acme` is denied on `/tenants/beta/*`.

## Common mistakes
- Doing only coarse gateway authorization and assuming tenant-level object checks are covered (they are not).
- Confusing `401` (not authenticated) with `403` (authenticated but not allowed).
- Hardcoding policies in scattered config with no versioning or tests.

## What to watch (metrics)
- 403 rate by route/scope, policy evaluation latency, authorization-bypass audit failures.

## 30-second interview answer
"Gateway authorization enforces coarse, uniform policy — scopes, roles, and tenant boundaries — on an already-authenticated identity, denying with 403 before traffic reaches services. Domain/object-level authorization remains in the service, and complex rules go in a policy engine."
