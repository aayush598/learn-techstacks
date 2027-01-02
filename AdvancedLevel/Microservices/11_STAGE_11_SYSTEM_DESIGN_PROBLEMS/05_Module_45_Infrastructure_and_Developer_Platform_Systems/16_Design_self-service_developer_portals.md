# Design self‑service developer portals

> **Design self‑service developer portals** · Module 45 — Infrastructure and Developer Platform Systems

## The idea in plain words
A self‑service developer portal provides a web‑based UI or CLI that lets developers provision resources, deploy services, and manage configurations without direct infrastructure access; it abstracts away the complexity of IaC, RBAC, and while enforcing organizational policies.

## Why you care
Developer productivity hinges on removing friction; when developers must raise tickets, wait for infra teams, or manually craft kubectl/Terraform commands, velocity drops. A portal gives instant, policy‑controlled access to common resources.

## Portal capabilities
1. **Resource creation wizards:** step‑by‑step UI to create namespaces, Deployments, Services, or DB instances with sensible defaults and required tags.
2. **Policy enforcement:** underlying OPA/Gatekeeper policies validate requests in real‑time; invalid requests are rejected with clear error messages and suggested fixes.
3. **Resource quotas visibility:** each developer sees their quota usage (CPU, memory, storage) against their team’s limits; auto‑scale requests can be submitted.
4. **One‑click deployments:** pre‑packaged application templates (e.g., "micro‑service", "data‑pipeline") that scaffold a Helm chart, CI pipeline, and monitoring stack with a single click.
5. **Audit logging:** every action is logged with user, timestamp, and resource changes; logs flow to the security/compliance team.

## Picture the flow
```text
Developer → Portal UI → Policy check (OPA/Gatekeeper) → Resource creation (Terraform/Helm) → Terraform/Helm apply → Audit log → Quota update → Confirmation UI
```

## A concrete example
An internal developer portal at `devops.company.com`; a developer clicks “Create API service”, selects “Go micro‑service template”, enters a name, and the portal scaffolds a Helm chart with readiness/liveness probes, adds the service to the internal DNS, and assigns the appropriate quota; the developer clicks “Deploy” and the platform applies the Helm chart via Argo CD; the portal shows a success badge and a link to the live service.

## Common mistakes
- Portals that allow creating resources that violate compliance policies (no real‑time policy check).
- Over‑exposing infrastructure details (the portal should abstract away IaC syntax).
- No audit logging or unclear ownership of created resources.

## What to watch (metrics)
- Portal usage rate, creation success/failure rate, policy rejection count, quota over‑usage incidents, audit‑log coverage.

## 30-second interview answer
"A self‑service developer portal gives developers instant, policy‑controlled access to provision resources and deploy services via wizards and one‑click templates; I enforce real‑time policy checks, quota visibility, and audit logging so speed doesn't compromise compliance."
