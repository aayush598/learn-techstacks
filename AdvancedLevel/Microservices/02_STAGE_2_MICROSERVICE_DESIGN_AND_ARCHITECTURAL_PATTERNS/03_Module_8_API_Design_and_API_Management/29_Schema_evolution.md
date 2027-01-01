# Schema evolution

> **Schema evolution** · Module 8 — API Design and API Management

## The idea in plain words
Schema evolution is changing the structure of data (JSON responses, events, DB tables, Protobuf messages) over time without breaking existing readers or writers.

## Why you care
Schemas always change as requirements grow. A disciplined evolution strategy (expand → migrate → contract) keeps producers and consumers deployable independently instead of requiring lockstep releases.

## The expand-and-contract pattern
1. **Expand:** add the new field/column while keeping the old one (both written).
2. **Migrate:** backfill/read and switch consumers to the new field; verify parity.
3. **Contract:** stop writing the old field, then remove it after all consumers migrated.

## Safe vs unsafe changes
- **Safe:** add optional fields, add new enum values (with tolerant readers), widen numeric types carefully.
- **Unsafe:** rename/remove fields, change types, make optional fields required, repurpose a field's meaning.

## Picture the flow
```text
Expand:   {total, amount_cents}   (old + new both present)
Migrate:  consumers switch to amount_cents
Contract: remove total once no consumer reads it
```

## A concrete example
To rename `user_id` to `customer_id`, the service first returns both, consumers migrate to `customer_id`, telemetry confirms zero `user_id` reads, then `user_id` is dropped.

## Common mistakes
- Removing the old field in the same deploy that adds the new one (no overlap).
- Reusing a field name with a different type or meaning.
- Forgetting to backfill historical data for the new field.

## What to watch (metrics)
- Old-vs-new field usage over time, schema validation failures, migration completion percentage.

## 30-second interview answer
"I evolve schemas with expand → migrate → contract: add the new field alongside the old, migrate and backfill consumers with telemetry, then remove the old field only when reads hit zero. Renames and type changes never happen in one step."
