# Configuration validation

> **Configuration validation** · Module 9 — Service Discovery and Configuration Management

## The idea in plain words
Configuration validation checks that config values are well-formed, complete, and safe (types, ranges, required keys, cross-field rules) before they are applied to running services.

## Why you care
A single bad value (`timeout=0`, missing DB host, negative pool size) can crash an entire fleet on startup or on a dynamic refresh. Validation turns a potential outage into a rejected change.

## What to validate
1. **Schema:** required keys, types, allowed enums, unknown-key rejection.
2. **Ranges & constraints:** positive timeouts, pool sizes within DB limits, valid URLs/CIDRs.
3. **Cross-field rules:** e.g. `idle_timeout < connection_max_age`, TLS cert present if `https=true`.
4. **Secrets/reference checks:** referenced secrets exist and are accessible.
5. **Compatibility:** config matches the app version reading it (schema version).

## Picture the flow
```text
Config change -> schema + range + cross-field validation (CI + at load/refresh)
   -> valid: apply | invalid: reject change + alert, keep last-good config
```

## A concrete example
A proposed change sets `read_timeout_ms=0`; validation rejects it at PR time (must be >0 and < total deadline), preventing a fleet-wide hang.

## Common mistakes
- Validating only in CI but not at runtime load (a hand-edited override bypasses checks).
- Silent defaults that mask typos in key names.
- Skipping cross-field consistency checks, allowing logically impossible settings.

## What to watch (metrics)
- Validation rejection count, runtime config-load failures, unknown-key findings.

## 30-second interview answer
"I validate config against a versioned schema with type/range/cross-field rules both in CI and at runtime load/refresh, rejecting invalid changes and keeping last-known-good config. This stops a typo from taking down the fleet."
