# Design CI/CD pipelines for platform teams

> **Design CI/CD pipelines for platform teams** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
CI/CD pipelines for platform teams automate the build, test, and delivery of platform components (service images, Helm charts, Infrastructure as Code, configuration) while enforcing quality gates, security scans, and version‑controlled promotions across environments.

## Why you care
Platform teams ship frequent updates to core services, APIs, and infrastructure; a robust CI/CD pipeline reduces human error, enforces consistency, and provides fast feedback so developers can iterate safely.

## Pipeline stages
1. **Source:** Git trigger (push, PR); pipeline pulls the relevant manifests, code, or IaC definitions.
2. **Build:** compile code, generate container images (Docker/Pack), package Helm charts, or render Terraform/IaC; cache layers for speed.
3. **Test:** unit tests, integration tests, contract tests (pact), security scans (SAST, DAST), container vulnerability scans (Trivy, Snyk); fail the pipeline on any gate failure.
4. **Push:** push the built image to the container registry, commit the rendered manifests to a GitOps branch.
5. **Promote:** automated promotion to dev → staging → prod; each stage runs its own set of smoke tests and performance checks; manual approval gate can be inserted before prod.
6. **Release:** tag the image/digest, update the GitOps manifest (Argo CD/Flux), and trigger the sync.

## Picture the flow
```text
Git push → CI: build + test → CD: promote dev → smoke test → promote staging → integration test → promote prod → CD dashboard
```

## A concrete example
A GitHub Actions workflow builds a Go service, runs `go test`, containers it with `docker build`, runs Trivy for vulnerability scan, pushes to GitHub Container Registry, and opens a PR to update the Argo CD Application set; on merge, Argo CD syncs the new image; a manual approval gate in the prod environment runs integration tests before the release.

## Common mistakes
- Skipping security scans in the pipeline (known vulnerabilities reach production).
- Over‑long pipeline times (>30 min) that discourage frequent commits.
- No rollback strategy if a prod promotion fails; pipeline leaves cluster in inconsistent state.

## What to watch (metrics)
- Pipeline duration, test pass rate, scan vulnerability count, promotion success/failure rate, manual‑gate approval time, rollback frequency.

## 30-second interview answer
"A CI/CD pipeline for platform teams automates build, test, and promotion of platform components through staged environments; I enforce security scans, caching for speed, and manual approval gates before prod, monitoring duration and success rates to keep feedback fast."
