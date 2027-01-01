# Consumer driven contracts

> **Consumer driven contracts** · Module 8 — API Design and API Management

## The idea in plain words
Consumer-driven contracts (CDC) let each *consumer* declare the exact expectations it has of a provider ("this endpoint must return `id`, `status`, `total`"), and the provider verifies every consumer's contract in CI before deploying.

## Why you care
Providers can't know every way consumers use their API. CDC flips the responsibility: consumers specify what they actually need, so providers can change freely *except* on things someone depends on.

## How it works, step by step
1. Each consumer writes a contract (e.g. Pact) with request/response expectations from its tests.
2. Contracts are published to a broker with consumer/provider names and versions.
3. Provider CI fetches all relevant contracts and replays them against the candidate build.
4. A failing contract blocks the provider deploy until fixed or the consumer migrates.
5. `can-i-deploy` checks verify compatibility before releasing either side.

## Picture the flow
```text
Consumer tests -> publish Pact to broker -> Provider CI verifies all pacts
   -> compatible? deploy | breaking? block PR
```

## A concrete example
The `checkout` consumer publishes a pact requiring `GET /orders/{id}` → `total` (integer). When the orders team changes `total` to a string, verification fails and blocks the deploy.

## Common mistakes
- Writing contracts that mirror the entire provider schema (couples everyone to unused fields).
- Running verification manually instead of as a CI gate.
- Not handling provider state setup (fixtures) for contract replay.

## What to watch (metrics)
- Contract verification pass rate, number of consumers per provider, breaking changes blocked pre-deploy.

## 30-second interview answer
"CDC has consumers publish their minimal expectations to a broker, and providers verify all of them in CI before deploying. It lets providers evolve aggressively without breaking anyone, because compatibility is checked against real consumer needs."
