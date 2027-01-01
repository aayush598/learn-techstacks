# Forward compatibility

> **Forward compatibility** · Module 8 — API Design and API Management

## The idea in plain words
Forward compatibility means an older client tolerates a newer server — it ignores unknown fields, unknown enum values, and new endpoints without crashing. It is the client-side half of safe API evolution.

## Why you care
Servers deploy before clients can update. A client that fails on an unexpected field or status code will break the moment the server adds a harmless feature. Robust clients make rollouts painless.

## How it works, step by step
1. **Ignore unknown fields:** JSON deserializers should not fail on new keys (Postel's law: be conservative in what you send, liberal in what you accept).
2. **Handle unknown enum values:** treat unrecognized status/type strings as a safe default, not a crash.
3. **Avoid strict schema validation** on responses from newer servers.
4. **Use tolerant readers / generated clients** configured to skip unknown properties.
5. Gate truly essential new behavior behind explicit version negotiation.

## Picture the flow
```text
Old client <- 200 {"id":1,"total":100,"currency":"USD"} (new field)
   -> ignores "currency" -> works fine (forward compatible)
   vs strict client -> "unknown field" exception -> outage
```

## A concrete example
A v1 mobile app receives a new `loyalty_points` field from the updated API; because its JSON parser ignores unknown keys, users on old app versions are unaffected.

## Common mistakes
- Generated clients with `failOnUnknownProperties=true`.
- Exhaustive enum switches that throw on a newly added enum value.
- Assuming only the server needs to be compatible.

## What to watch (metrics)
- Old-client error rate after server releases, deserialization failures, enum-rounding fallbacks.

## 30-second interview answer
"Forward compatibility means old clients survive new servers by ignoring unknown response fields and enum values rather than failing. I configure tolerant deserializers and safe enum defaults, which lets servers ship additive features without lockstep client deploys."
