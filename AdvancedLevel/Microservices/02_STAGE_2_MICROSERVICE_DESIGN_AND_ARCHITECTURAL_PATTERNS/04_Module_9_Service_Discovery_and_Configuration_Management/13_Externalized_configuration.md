# Externalized configuration

> **Externalized configuration** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Externalized configuration moves tunable settings out of compiled code and deployment artifacts into a separate store (files, env vars, config server), so the same build can run in different environments without rebuilding.

## Why you care
Hard-coded or baked-in config forces a rebuild and redeploy for every URL, timeout, or feature toggle change. Externalizing config enables environment promotion, faster changes, and cleaner separation of code from operational settings.

## Forms of externalization
1. **Environment variables:** simple, 12-factor standard, injected per deploy.
2. **Config files:** mounted files/ConfigMaps, read at startup.
3. **Config server / key-value store:** Spring Cloud Config, etcd, Consul KV, AWS AppConfig, Vault.
4. **Command-line flags / secrets mounts:** for overrides and sensitive values.

## Picture the flow
```text
Same immutable image + env-specific config (dev/staging/prod)
   -> deploy to each environment -> app reads config at startup/refresh
```

## A concrete example
One container image `orders:2.3.1` runs in staging with `DB_HOST=staging-db` and in prod with `DB_HOST=prod-db`, injected as env vars — no rebuild between environments.

## Common mistakes
- Baking environment-specific values into the image (breaks promotion).
- Putting secrets in plain env vars or config files committed to git (use a secrets manager).
- No validation, so a typo in config crashes the fleet at startup.

## What to watch (metrics)
- Config-driven deploy failures, config change frequency, secret-in-config audit findings.

## 30-second interview answer
"Externalized config keeps settings out of the binary — via env vars, mounted files, or a config server — so one immutable artifact promotes across environments. I validate config on load and keep secrets in a dedicated secrets manager."
