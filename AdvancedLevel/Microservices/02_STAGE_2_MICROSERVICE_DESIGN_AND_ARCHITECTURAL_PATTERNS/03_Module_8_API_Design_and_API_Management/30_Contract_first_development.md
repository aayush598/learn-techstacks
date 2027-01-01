# Contract first development

> **Contract first development** · Module 8 — API Design and API Management

## The idea in plain words
Contract-first development means writing and agreeing on the API schema (OpenAPI/Protobuf/AsyncAPI) *before* implementing provider or consumer code, then generating stubs from that contract.

## Why you care
When teams build code first and bolt on a spec later, integration mismatches surface late and the contract reflects accidental implementation details. Starting from a reviewed contract aligns teams early and enables parallel development.

## How it works, step by step
1. Design the contract in OpenAPI/Protobuf with reviewers from provider and consumer teams.
2. Lint and validate it (style, breaking-change rules).
3. Generate server and client stubs from the contract.
4. Implement provider and consumers in parallel against the agreed stubs.
5. Verify with contract tests; keep the contract in version control as the source of truth.

## Picture the flow
```text
Agree + lint contract -> codegen stubs -> parallel provider/consumer impl
   -> contract tests -> contract remains source of truth
```

## A concrete example
Two teams agree on `orders.proto` and an OpenAPI spec in a PR; codegen produces Go server and TypeScript client stubs, so both teams build independently and integrate on day one.

## Common mistakes
- Treating the spec as documentation written after coding (that's spec-last, not contract-first).
- Designing the contract in isolation without consumer review.
- Letting generated code edit the contract, causing drift.

## What to watch (metrics)
- Contract review turnaround, spec-vs-code drift, integration defects found pre- vs post-deploy.

## 30-second interview answer
"Contract-first means agreeing on and linting the OpenAPI/Protobuf schema before coding, then generating stubs so provider and consumer teams work in parallel against one source of truth. It catches mismatches at design time rather than integration time."
