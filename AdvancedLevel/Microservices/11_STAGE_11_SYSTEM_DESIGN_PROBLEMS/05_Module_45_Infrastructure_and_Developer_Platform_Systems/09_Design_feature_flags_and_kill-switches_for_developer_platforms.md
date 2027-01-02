# Design feature flags and kill-switches for developer platforms

> **Design feature flags and kill-switches for developer platforms** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Feature flags (a.k.toggles) are runtime switches that enable or disable a functionality for specific users, tenants, or percentages without deploying new code; a kill‑switch is a fast‑acting flag that instantly disables the feature across the entire fleet.

## Why you care
Flags decouple deployment from release, enable A/B testing, gradual rollouts, and provide an emergency stop button if a feature causes incidents; they give product and ops teams control without developer‑led deployments.

## Flag lifecycle
1. **Design:** define the flag key, targets (user/tenant/percentage), default value, and expiration date.
2. **Implementation:** inject the flag check via SDK, config file, or service mesh policy; keep the check lightweight (cache‑first, TTL‑refreshed).
3. **UI/Admin console:** non‑technical operators can toggle the flag, set percentages, and schedule expirations.
4. **Kill‑switch:** a single‑click flag that immediately flips the feature off for all users; logs the event for audit.
5. **Retirement:** after the feature is validated or deprecated, remove the flag and clean up code paths.

## Picture the flow
```text
User request → Flag SDK (cached state) → on/off decision → route to feature‑enabled path or fallback → metric emitted → kill‑switch overrides all
```

## A concrete example
A SaaS platform releases a new “export to PDF” feature; a flag `export_pdf_enabled` is set to 20 % of paid accounts; the kill‑switch can be flipped instantly if PDFs cause browser crashes; after two weeks, the flag is removed and the code path is deleted.

## Common mistakes
- Leaving flags in the codebase indefinitely (technical debt; flag explosion).
- Evaluating flags on every request without caching (latency overhead).
- No audit log of who toggled the flag and when, making incident investigation hard.

## What to watch (metrics)
- Flag evaluation latency, flip count per flag, kill‑switch activation count, flag‑related error rates, flag age/retirement status.

## 30-second interview answer
"Feature flags toggle functionality without deployment; a kill‑switch instantly disables the feature fleet‑wide; I keep flag checks cached with TTL, enforce audit logs, and retire flags aggressively after use."
