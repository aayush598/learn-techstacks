# Environment specific configuration

> **Environment specific configuration** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Environment-specific configuration supplies different values (endpoints, replica counts, timeouts, feature flags) for dev, staging, and prod while keeping the application code identical.

## Why you care
Environments genuinely differ — database hosts, scale, external credentials, and strictness. Overriding these per environment lets you test realistic behavior in staging and promote the exact same artifact to production safely.

## How it works, step by step
1. Define a **base config** shared by all environments (defaults, schema).
2. Layer **environment overrides** on top (dev/staging/prod values).
3. Inject overrides via env vars, per-env ConfigMaps, or config-server profiles/namespaces.
4. Validate the merged config against a schema at startup.
5. Promote the same build with only the environment binding changed.

## Picture the flow
```text
base.yaml + prod-overrides.yaml -> merged config -> validated -> app (same image)
   dev/staging use their own overrides, never different code
```

## A concrete example
Base config sets `timeout_ms=2000`; prod overrides `db_pool_size=100` and `payment_url=https://payments.prod`, while staging points to sandbox endpoints with smaller pools.

## Common mistakes
- Divergent code per environment ("works in staging, fails in prod").
- Copy-pasted config with no base/override layering (drift and missed settings).
- Production secrets checked into the staging config file.

## What to watch (metrics)
- Config drift between environments, promotion failures, missing-override incidents.

## 30-second interview answer
"I layer environment-specific overrides over a shared base config, validate the merged result, and deploy the identical image to every environment. That keeps promotion trustworthy while allowing real differences in endpoints, scale, and features."
