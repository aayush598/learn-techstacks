# Zero trust networking

> **Zero trust networking** · Module 3 — Networking Fundamentals for Distributed Systems

## The idea in plain words
Zero trust means never automatically trusting a request just because it comes from inside your network. Every connection is authenticated, authorized, encrypted, and continuously verified — regardless of location.

## Why you care
Perimeter-only security fails once an attacker is inside (phishing, compromised workload, insider). Microservices with east-west traffic need identity-based access control and mTLS so a breached service cannot move laterally.

## How it works, step by step
1. Give every workload a cryptographic identity (SPIFFE/SPIRE, mTLS certs, cloud IAM role).
2. Encrypt all traffic in transit with TLS/mTLS; verify identity on both sides.
3. Enforce least-privilege authorization per service and method (who can call what).
4. Apply continuous verification: short-lived credentials, policy checks, and anomaly detection.
5. Log and audit every allow/deny decision with strong identity attribution.

## Picture the flow
```text
Workload A (identity cert) --mTLS--> Workload B
   -> B verifies A's identity + authorization policy -> allow/deny + audit log
   (no implicit trust from "same VPC / same subnet")
```

## A concrete example
A service mesh issues short-lived SPIFFE certificates to pods; a policy allows only the `checkout` service identity to call `payments.charge`, denying a compromised `analytics` pod even on the same subnet.

## Common mistakes
- Equating "private VPC" with "trusted" and skipping mTLS internally.
- Using long-lived static credentials instead of short-lived, rotatable identities.
- Applying zero trust only at the edge while east-west traffic stays open.

## What to watch (metrics)
- mTLS coverage (% internal connections), policy deny rate, credential age/rotation, lateral-movement attempt alerts.

## 30-second interview answer
"Zero trust removes implicit network-based trust: every workload gets a cryptographic identity, traffic is mTLS-encrypted, and least-privilege policies authorize each call with short-lived credentials and audit logs. Networks are boundaries, not trust zones."
