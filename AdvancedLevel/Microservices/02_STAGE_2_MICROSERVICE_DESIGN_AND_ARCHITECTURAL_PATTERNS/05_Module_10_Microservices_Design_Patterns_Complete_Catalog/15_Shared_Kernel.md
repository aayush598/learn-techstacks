# Shared Kernel — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Two bounded contexts jointly own a small, explicitly agreed-upon subset of the domain model and its code.

## Plain-English explanation (read this first)
Two closely cooperating teams jointly own a very small piece of shared code — for example a Money value object or an identifier format. Because both teams change it together, every change needs joint review. Keep it tiny: as soon as business entities end up in the shared kernel, every change becomes a negotiation between teams.

## How it works — step by step
1. Identify a small, stable concept both contexts truly share (value objects, ID specs).
2. Write a joint ownership contract naming reviewers and test obligations.
3. Keep business entities and volatile rules out of the shared package.
4. Version it and run both teams' test suites before any release.
5. Prefer duplication or an ACL when joint review becomes a bottleneck.

## Picture
```plaintext
Context A [Pricing] ----+
                        +--> [Shared Kernel: Money, Currency, OrderId spec]
                        |      joint ownership + change review
Context B [Billing] ----+
```
```mermaid
flowchart LR
  A[Pricing Context] --> K[(Shared Kernel
Money / Currency / IDs)]
  B[Billing Context] --> K
  K -.->|joint owners: Team A + Team B| G[Change Agreement / CI Review]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Shared Kernel | A small model jointly owned by two bounded contexts. |
| Joint ownership | Both teams must approve changes to the shared code. |
| Value object | An immutable object defined by its values, like Money(10,'USD'). |
| Change review | Mandatory review by all owning teams before release. |
| Semantic drift | Two copies of a concept slowly diverging in meaning. |
| Bounded context boundary | The line where one model's meaning stops. |
| Tiny core | The discipline of keeping shared code minimal. |
| ACL alternative | Use a translator when you cannot co-own the model. |

## Quick comparison

| Pattern | Shared Kernel | Anti-Corruption Layer | Published Language | Principal call |
|---|---|---|---|---|
| Model coupling | Joint ownership of small subset | Independent models + translation | Shared event/schema contract | Kernel only for tight, stable agreement |
| Governance | High (joint review) | Low (one-sided translation) | Medium (schema registry) | Cost of governance vs duplication |
| Scales to | 2-3 closely aligned contexts | Any number of legacy/foreign contexts | Many event consumers | Choose per relationship |

## Rules you must not break
- Shared code is small, stateless, and free of business workflow or persistence.
- Changes require review/approval from every owning team before release.
- Shared types are immutable value objects/specs, never mutable cross-service entities.

## Numbers and limits to remember
- Size guardrail: a shared kernel should be measured in hundreds of lines / a handful of value objects; if it grows past a few thousand lines or multiple packages, split it.
- Ownership guardrail: <=2-3 teams; with more teams, consensus cost dominates and a Published Language or ACL is healthier.
- Change cadence: kernel changes should be rare (e.g. <1/month); frequent changes indicate the contexts actually have different models.

## What breaks in production (and the fix)
- **Kernel becomes a shared domain library:** Every team adds its entities and helpers to 'common'; any change requires all services to redeploy and test. *Fix:* Enforce scope limits via CODEOWNERS, architecture tests, and a strict rule: value objects and IDs only.
- **Unequal ownership:** One team effectively maintains the kernel while the other consumes and blocks changes without contributing. *Fix:* Require active co-ownership and review SLAs, or convert to Customer/Supplier / ACL.
- **Breaking change ships:** A field type changes in the kernel; one context discovers it in production. *Fix:* Semantic versioning, additive-only changes, consumer contract tests in kernel CI, and staged rollout.

## What to measure
- shared_kernel_public_surface_size (LOC/types exported) — guard against bloat.
- kernel_change_review_latency and cross_team_build_breakages.
- consumer_version_skew (% services on latest compatible kernel version).
- kernel_change_frequency — high frequency signals misplaced shared model.

## Security and privacy in plain words
- Because kernel code is imported into multiple services' process memory, a vulnerability or malicious change has a wide blast radius; require signed releases, pinned digests, and mandatory two-team review.
- Keep secrets, credentials, and environment-specific configuration out of shared artifacts.

## Real-world examples
1. DDD literature (Eric Evans) uses two teams sharing a 'Ledger/Accounting' kernel as the canonical example: tightly aligned contexts with a joint change agreement reduce duplication without merging contexts.
2. Multi-service fintech platforms commonly share a small `Money`/`Currency`/rounding kernel so pricing, billing, and settlement cannot disagree on arithmetic, while keeping their own aggregates private.

## Fast interview answers

### Q1. How is a Shared Kernel different from a common/shared library?

**Answer:** A common library is technical code (logging, HTTP, telemetry) with one owner and broad reuse. A Shared Kernel is *domain* code with *joint* ownership by a small number of bounded contexts and an explicit governance agreement. Both can rot, but a Shared Kernel rots specifically when the shared domain concepts diverge and one team's semantics get imposed on another.

### Q2. When would you refuse a request to put something in the Shared Kernel?

**Answer:** When it is an entity with a lifecycle, contains business policy specific to one context, touches persistence, requires frequent change, or more than 2-3 teams need it. Those cases call for duplication (cheap), an ACL (if foreign semantics), or a Published Language (for event contracts).

### Q3. How do you keep deployment independence when two services share kernel code?

**Answer:** Publish the kernel as a versioned artifact with strict backward compatibility; each service pins its version and upgrades independently within a deprecation window. Contract/compatibility CI tests run against known consumers before a kernel release, so no lockstep deploy is required.

## Mistakes to avoid
- Using 'Shared Kernel' as a justification for a giant shared domain model library.
- Allowing one team to unilaterally change kernel semantics that another context depends on.
- Sharing persistent entities or database access through the kernel.

## 1-minute sign-off checklist
- [ ] Shared surface limited to immutable value objects, IDs, and universal rules.
- [ ] Joint ownership with CODEOWNERS from all participating teams.
- [ ] Semantic versioning, additive-only changes, and consumer contract tests.
- [ ] Scope and exit criteria documented (size/team-count/change-frequency triggers).
- [ ] No entities, business workflows, or persistence in the kernel.
