# API deprecation

> **API deprecation** · Module 8 — API Design and API Management

## The idea in plain words
API deprecation is the structured process of telling consumers an endpoint/version/field is going away, giving them a migration window and a replacement, then finally removing it.

## Why you care
Deprecated APIs that are silently killed cause outages; APIs that are never killed accumulate forever. A clear deprecation policy balances consumer stability with long-term maintainability.

## The deprecation lifecycle
1. **Announce:** mark with `Deprecation: true` and `Sunset: <HTTP-date>` headers, docs banner, changelog, and direct owner outreach.
2. **Provide a replacement:** document the new endpoint/version and a migration guide, keeping both live during the window.
3. **Instrument:** track remaining traffic per deprecated contract and identify consumers.
4. **Warn:** escalate notices as the sunset date nears (and optionally add `Warning` headers).
5. **Sunset:** remove only after traffic reaches zero or the agreed deadline, with a graceful error if stragglers remain.

## Picture the flow
```text
Announce (Deprecation + Sunset) -> parallel old+new with migration guide
   -> monitor traffic -> remind stragglers -> remove at sunset date
```

## A concrete example
`/v1/orders` gets `Deprecation: true`, `Sunset: Wed, 01 Jul 2027 00:00:00 GMT`, and a link to the `/v2` migration guide; after traffic drops to zero in June, it is retired.

## Common mistakes
- Removing an API with no notice or migration path.
- Leaving deprecation in "planned" state indefinitely with no sunset date.
- Deprecating without telemetry on who still calls it.

## What to watch (metrics)
- Traffic to deprecated endpoints over time, number of remaining consumers, sunset-deadline adherence.

## 30-second interview answer
"Deprecation is a managed sunset: publish `Deprecation`/`Sunset` headers and a migration guide, run old and new in parallel, track consumer traffic, and remove only after the agreed window with zero stragglers."
