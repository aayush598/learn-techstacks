# Design infrastructure as code pipelines for platforms

> **Design infrastructure as code pipelines for platforms** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
Infrastructure as Code (IaC) pipelines automate the provisioning, configuration, and lifecycle of platform resources (clusters, networking, storage, IAM) using declarative definitions stored in version control; the pipeline enforces policies, runs tests, and delivers infrastructure changes in a controlled, repeatable manner.

## Why you care
Platform teams manage dozens of interdependent resources; manual provisioning is error‑prone, slow, and impossible to audit. IaC pipelines bring software‑engineering practices (version control, CI/CD, testing, review) to infrastructure, ensuring consistency, compliance, and rapid delivery.

## Pipeline stages
1. **Plan:** `terraform plan` / `pulumi preview` shows what changes will be applied; reviewers approve via pull request.
2. **Apply:** on merge, the pipeline runs the IaC tool to create/update resources; sensitive values are passed via secret managers.
3. **Verify:** post‑apply checks validate resource health (cluster nodes ready, connectivity tests, policy compliance).
4. **Sync:** optional drift detection compares live state against the declarative state; auto‑remediates or flags drift.
5. **Rollback:** pipeline can invoke `terraform apply -target` or `pulumi rollback` to revert a failed change.

## Picture the flow
```text
Git PR → Terraform plan → Review → Git merge → CI runs terraform apply → Post‑verify → Drift detection → Production
```

## A concrete example
A GitHub Actions workflow runs `terraform init && terraform plan -out=plan.out` on PR comment; on merge, it runs `terraform apply -auto-approve`; then `terraform validate` and `checkov` policy scan pass; drifts are detected by `terraform plan -target` and reported in Slack.

## Common mistakes
- Applying `auto‑approve` in production pipelines without mandatory review.
- Storing secrets in plain text within Terraform variables.
- Omitting drift detection, leading to configuration drift that goes unnoticed for months.

## What to watch (metrics)
- Pipeline success/failure rate, plan‑apply duration, review cycle time, drift detection rate, secret‑access violations.

## 30-second interview answer
"IaC pipelines automate infrastructure provisioning via Git‑driven declarative definitions; I embed plan‑review gates, policy‑as‑code checks (Checkov/TFSEC), and drift detection so changes are safe, auditable, and repeatable."
