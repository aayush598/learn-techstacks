# Immutable Infrastructure — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Never modify running servers in place; replace them with freshly provisioned instances from versioned, tested images or declarations.

## Plain-English explanation (read this first)
Never patch a running server in place. Instead build a new image or infrastructure definition from code, deploy fresh instances, and delete the old ones. Because nothing drifts after creation, every environment is reproducible and 'rollback' means redeploying a known-good artifact. IaC plus GitOps extends immutability from images to networks, config, and databases.

## How it works — step by step
1. Define infrastructure in code (Terraform/Pulumi) and images from pinned Dockerfiles.
2. Build signed, versioned artifacts in CI; promote the same digest across environments.
3. Reject unapproved or mutated workloads with admission policies.
4. Replace rather than mutate; keep config/secrets external and versioned.
5. Continuously reconcile declared vs actual state with GitOps (Argo CD/Flux).

## Picture
```plaintext
Git (code + IaC + config) -> CI (build image + plan) -> [Immutable Artifact + Version]
   Replace (not mutate): new instances from artifact; old ones drained & terminated
   Drift detector: actual infra vs declared state -> alert/reconcile
```
```mermaid
flowchart LR
  G[Git: Code + IaC] --> CI[CI: Build + Test + Plan]
  CI --> ART[(Versioned Immutable
Image / Artifact)]
  ART --> REPL[Replace Instances
rolling/blue-green]
  IaC[Declarative Infra State] --> DET[Drift Detection]
  DET -->|diff| ALERT[Alert / Reconcile]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Immutability | Replace resources instead of editing them in place. |
| Drift | Difference between declared config and live state. |
| Golden image | Approved base artifact used everywhere. |
| Content digest | Hash that pins exact artifact bytes. |
| IaC | Infrastructure as Code. |
| GitOps | Git as the single source of truth with automated reconciliation. |
| Reconciliation loop | Continuously correcting live state to match Git. |
| Admission control | Policy gate (OPA/Kyverno) at deploy time. |
| SBOM | Software Bill of Materials listing dependencies. |
| Signed artifact | Cryptographically verified provenance. |
| Pets vs cattle | Unique hand-tuned servers vs replaceable identical ones. |

## Quick comparison

| Practice | Immutable Infrastructure | Mutable / In-place | Principal call |
|---|---|---|---|
| Drift | None by construction; detectable | Snowflakes accumulate | Immutable wins for reliability |
| Rollback | Redeploy known-good version | Undo manual steps (often impossible) | Immutable wins for audit/ops |
| Security patching | Rebuild base image + replace | SSH patch each host | Immutable wins at fleet scale |
| Cost/speed | Replace cycle; needs automation | Quick one-off fixes | Invest in automation to remove the tax |

## Rules you must not break
- No in-place changes to running instances; every change ships as a new versioned artifact.
- Infrastructure is declared in version-controlled code with drift detection.
- The same artifact digest is promoted across environments.

## Numbers and limits to remember
- Drift target: zero unapproved live changes; drift detection cadence minutes-hours with automatic alert on console/API mutations outside IaC.
- Base-image patch SLA: automated rebuild + rollout of CVE-fixed images within defined window (e.g. critical CVEs <24-48h) across all services.
- Mean time to rollback: one command/pipeline run with a pinned prior digest, independent of how many manual edits happened.

## What breaks in production (and the fix)
- **Emergency SSH hotfix:** An incident responder patches a running instance directly; the fix is lost on the next replacement and invisible to code review. *Fix:* Allow break-glass only with audited logging, mandatory follow-up PR to the source artifact, and automated revert on replacement.
- **IaC state drift/corruption:** Manual console changes cause Terraform apply to destroy/recreate unexpected resources. *Fix:* Drift detection, imported resources reviewed in PRs, remote locked state, and plan review gates.
- **Secrets baked into images:** A config value or token is baked into an immutable image, leaking via registry/artifact history. *Fix:* Inject secrets at runtime from a secrets manager; version references, not values; scan images for secrets.

## What to measure
- infra_drift_count and unapproved_console_change_count.
- artifact_digest_promotion_consistency (same digest across envs).
- image_rebuild_and_rollout_time for critical CVEs.
- rollback_success_rate and time_to_rollback.

## Security and privacy in plain words
- Immutable, signed images plus SBOMs strengthen supply-chain security (SLSA-style provenance) and make incident forensics deterministic — you know exactly what code ran.
- Lock down SSH/console write access, enforce policy-as-code admission (OPA/Kyverno, SCPs), and keep secrets out of artifacts.

## Real-world examples
1. Netflix's Bakery/AMI baking and modern container/Kubernetes deployments are built on immutable artifacts — replace, don't repair — enabling rapid, auditable rollouts at massive fleet scale.
2. IaC (Terraform/Pulumi) plus GitOps (Argo CD/Flux) extends immutability from images to infrastructure declarations, with continuous reconciliation against Git as the source of truth.

## Fast interview answers

### Q1. How do you handle urgent production fixes without violating immutability?

**Answer:** Use a break-glass path that is audited and time-bound: fix the source artifact/IaC and push a new versioned release through an expedited but automated pipeline; if a live manual mitigation is unavoidable, log it, alert on the drift, and require a follow-up PR plus replacement so the running state converges back to the declared artifact.

### Q2. What is the difference between immutable images and GitOps/IaC?

**Answer:** Immutable images make the *runtime artifact* unchanging and replaceable; IaC/GitOps make the *infrastructure and configuration declarations* versioned and continuously reconciled to Git. Together they cover both layers so neither servers nor infra settings drift from reviewed source.

### Q3. Where does immutability stop — what remains mutable?

**Answer:** Stateful data: databases, object stores, queues, and their schemas. Those cannot be 'replaced' casually, so they require controlled, backward-compatible migrations (expand/contract), backups/PITR, and reconciliation — which is why immutable deployment pairs naturally with expand/contract database discipline.

## Mistakes to avoid
- SSH/hotfixing production instances without converging the change back into source.
- Baking environment secrets or config into immutable images.
- Unmanaged console changes that cause IaC drift and plan surprises.

## 1-minute sign-off checklist
- [ ] Versioned, signed immutable artifacts promoted by digest across environments.
- [ ] Infrastructure declared in IaC/GitOps with drift detection and plan gates.
- [ ] Runtime config/secrets injected from managed stores, not baked in.
- [ ] Centralized automated base-image/CVE rebuild and replacement pipeline.
- [ ] Audited break-glass process with mandatory convergence; rollback drill passed.
