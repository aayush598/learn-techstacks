# Design environment promotion workflows (dev→staging→prod)

> **Design environment promotion workflows (dev→staging→prod)** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Environment promotion workflows formalize the process of moving validated changes from a development namespace to a staging namespace, and then to production, with automated health checks, approval gates, and rollback mechanisms at each step.

## Why you care
Without a defined promotion workflow, changes can get stuck, drift between environments, or reach production unvalidated; a formal workflow ensures consistency, accountability, and rapid, safe delivery.

## Workflow stages
1. **Development (dev):** developers push feature branches; CI runs tests; changes are deployed to a dev namespace for manual QA and feedback.
2. **Staging (staging):** approved changes are promoted to a staging namespace that mirrors production configuration; end‑to‑end integration tests, load‑tests, and canary releases run; stakeholders sign off.
3. **Production (prod):** after staging sign‑off, the change is promoted to the prod namespace; a final health‑check window (e.g., 15 min) monitors metrics; if issues arise, a one‑click rollback to the previous version is available.
4. **Archive:** after successful promotion, the change is archived in Git with a release tag and documentation updated.

## Picture the flow
```text
Dev branch → CI passes → Deploy to dev → Manual QA → Promote to staging → Integration & canary tests → Stakeholder sign‑off → Promote to prod → 15‑min health window → Archive + tag
```

## A concrete example
A platform team uses Argo CD with `promote` actions; after a PR merges, Argo CD automatically promotes the Application from the `dev` namespace to `staging`; the team runs a 5‑minute canary; if no 5xx errors, they approve promotion to `prod`; a final 15‑minute health window verifies SLIs; on success, the change is tagged `v2.3.0` in Git and Argo CD archives the previous version.

## Common mistakes
- Promoting to prod without a health‑check window (bugs reach users).
- No stakeholder sign‑off gate, leading to unverified changes in production.
- Promoting configuration drift (staging and prod diverge over time).

## What to watch (metrics)
- Promotion success rate, time‑to‑promote, health‑window incident count, rollback frequency, stakeholder approval latency.

## 30-second interview answer
"Environment promotion workflows move changes through dev → staging → prod with automated health checks, approval gates, and a rollback window; I enforce a 15‑minute health window before prod, require stakeholder sign‑off, and archive every promotion in Git."
