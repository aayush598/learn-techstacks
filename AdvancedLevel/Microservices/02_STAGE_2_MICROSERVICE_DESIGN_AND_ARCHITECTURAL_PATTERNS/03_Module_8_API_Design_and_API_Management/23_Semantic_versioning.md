# Semantic versioning

> **Semantic versioning** · Module 8 — API Design and API Management

## The idea in plain words
Semantic versioning (SemVer) uses `MAJOR.MINOR.PATCH` to communicate the kind of change: MAJOR = breaking, MINOR = backward-compatible new features, PATCH = backward-compatible bug fixes.

## Why you care
It gives consumers a machine-readable signal of upgrade risk. A `1.4.2 → 1.5.0` bump should be safe to adopt; `1.5.0 → 2.0.0` means plan a migration.

## The rules
1. **MAJOR** — incompatible API changes (removing/renaming fields, changing types or semantics).
2. **MINOR** — new functionality added in a backward-compatible way (new optional field, new endpoint).
3. **PATCH** — backward-compatible bug fixes.
4. **Pre-release / build** suffixes: `2.0.0-rc.1`, `2.0.0+build.5`.
5. Version the API contract (and SDKs), not every internal deploy.

## Picture the flow
```text
1.2.3 -> 1.2.4 (patch: fix) -> 1.3.0 (minor: add field) -> 2.0.0 (major: break)
```

## A concrete example
Adding an optional `currency` field to the order response is `1.3.0`; renaming `total` to `amount` (old clients break) requires `2.0.0` and a new major API version.

## Common mistakes
- Bumping MAJOR for every release (version exhaustion, consumer fatigue).
- Slipping breaking changes into a MINOR/PATCH (breaks trust in SemVer).
- Applying SemVer to internal build numbers rather than the public contract.

## What to watch (metrics)
- Breaking changes released without a MAJOR bump, consumer SDK upgrade lag, major-version adoption curve.

## 30-second interview answer
"SemVer's `MAJOR.MINOR.PATCH` encodes breaking changes, compatible features, and compatible fixes respectively. I keep additive changes in MINOR, reserve MAJOR for breaks paired with an API version bump, and enforce it with contract tests."
