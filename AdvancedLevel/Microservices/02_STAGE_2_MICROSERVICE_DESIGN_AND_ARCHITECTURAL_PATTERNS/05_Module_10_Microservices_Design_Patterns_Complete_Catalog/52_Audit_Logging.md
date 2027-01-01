# Audit Logging — Fast Mastery Notes

> **Folder:** Stage 2 / Module 10 — Microservices Design Patterns Complete Catalog
> **One-line idea:** Record an immutable, tamper-evident history of security-relevant and business actions with actor, timestamp, target, and outcome.

## Plain-English explanation (read this first)
Audit Logging answers 'who did what, to which resource, when, and with what outcome' as legally usable evidence — logins, permission changes, payments, data exports. Unlike ordinary logs, audit records must be complete (including failures), immutable/tamper-evident, and retained for years in independent WORM storage, while secrets and PII stay redacted.

## How it works — step by step
1. Define an event taxonomy covering authN/authZ, admin, data-access, and business actions.
2. Emit both success and failure outcomes atomically with the state change (or via Outbox).
3. Ship to append-only/WORM storage with hash chaining or signatures.
4. Set independent long retention and legal hold; encrypt and restrict reads.
5. Redact secrets/PII and run periodic integrity + restore drills.

## Picture
```plaintext
Action: admin@corp changes tenant_42 billing plan
  -> Atomic business tx + audit event {actor, action, target, before/after, ts, trace_id, source_ip}
  -> Tamper-evident append-only store (WORM / hash chain, independent retention)
  -> SIEM alerts on high-risk actions; immutable archive for compliance
```
```mermaid
flowchart LR
  ACT[Actor / Admin / User Action] --> SVC[Service
atomic state + audit outbox]
  SVC --> DB[(Business DB)]
  SVC --> AUD[Audit Stream
append-only / signed]
  AUD --> SIEM[SIEM / Alerting]
  AUD --> WORM[(Immutable Archive
retention policy)]
```

## Key concepts & terms (mini glossary)

| Term | Simple meaning |
|---|---|
| Audit event | A recorded security/business action with actor and outcome. |
| Actor | Human user or workload identity performing the action. |
| Target resource | What was read/changed (tenant, record, config). |
| Outcome | Success, denial, or failure — all must be recorded. |
| Tamper-evident | Any edit or deletion is detectable (hash chain/signature). |
| Hash chain | Each record includes the previous record's hash. |
| WORM storage | Write-Once-Read-Many storage that cannot be overwritten. |
| Legal hold | Suspending deletion for an investigation. |
| Retention policy | How long records are kept (often years). |
| Separation of duties | App writers cannot delete audit history. |
| Completeness check | Comparing state changes to emitted audit events. |
| SIEM | Security system that ingests and alerts on audit logs. |
| Audit the auditors | Logging every query made against audit logs. |

## Quick comparison

| Log type | Audit Log | Application Log | Metric | Principal call |
|---|---|---|---|---|
| Purpose | Accountability / compliance / forensics | Debugging / operations | SLOs / trends | Separate pipelines & retention |
| Integrity | Immutable / tamper-evident | Mutable / rotatable | Aggregated | WORM/hash-chain for audit |
| Completeness | 100% of covered actions | Sampled acceptable | Aggregated | Atomic with state change |
| Consumers | Compliance, SIEM, investigations | Engineers | SRE/autoscaling | Different SLAs and access |

## Rules you must not break
- Every security/business-critical action produces a complete, immutable audit event.
- Audit emission is atomic with (or reliably outboxed from) the action; failures are also recorded.
- Audit storage is append-only/tamper-evident with independent retention and access control.

## Numbers and limits to remember
- Clock synchronization: NTP/PTP drift <10-50ms across hosts so cross-service audit timelines are orderable for forensics.
- Retention: commonly 1-7 years for regulated financial/healthcare audit trails with legal-hold support; design storage cost and tiering accordingly.
- Integrity verification cadence: periodic hash-chain/signature verification and restore drills (e.g. monthly/quarterly) to prove logs are complete and readable.

## What breaks in production (and the fix)
- **Audit logs lost with app logs:** Applying the 7-day application log retention deletes audit history needed for a regulatory investigation. *Fix:* Separate audit pipeline/storage with independent retention and legal-hold policies.
- **Mutable audit store:** An insider or compromised admin edits/deletes records to cover unauthorized access. *Fix:* Append-only/WORM storage, hash chaining/signatures, least-privilege credentials, and external replication.
- **Missing failure events:** Only successful actions are audited, so brute-force attempts and denied privilege escalations leave no trace. *Fix:* Audit success and failure outcomes, especially authentication, authorization, and admin changes.

## What to measure
- audit_event_completeness (state changes vs emitted audit events; must be 100%).
- audit_delivery_lag and audit_write_failure_total (page on failures — gaps are compliance violations).
- integrity_verification_pass_rate and last_successful_restore_drill_age.
- audit_log_query_count (audit the auditors) and unauthorized_access_attempts.

## Security and privacy in plain words
- Audit logs are high-value evidence: encrypt at rest/in transit, enforce strict RBAC with separation of duties (application writers cannot delete, operators cannot silently alter), and replicate to an independent security account.
- Never store raw secrets/passwords in audit payloads; redact before emission and validate with automated tests.

## Real-world examples
1. Double-entry ledgers and financial systems (PCI-DSS, SOX) require immutable audit trails of every posting, adjustment, and privileged action, often shipped to WORM/SIEM systems.
2. Cloud providers (AWS CloudTrail, GCP Audit Logs) implement managed audit logging with separate retention, integrity controls, and integration into security monitoring.

## Fast interview answers

### Q1. How do you guarantee audit logs are never missing for a state change?

**Answer:** Emit the audit record in the same local database transaction as the business change, or write it to a Transactional Outbox committed atomically with the state and relayed reliably. Treat audit delivery failures as page-worthy (a gap is a compliance violation), monitor completeness by comparing state-change counts to audit events, and never drop audit events under load.

### Q2. How do you make audit logs tamper-evident?

**Answer:** Ship to an independent append-only/WORM store with restricted credentials (writers cannot delete or overwrite), chain record hashes or sign batches with a key held outside the application's trust boundary, replicate to a separate security account, and run periodic integrity-verification and restore drills.

### Q3. Should audit logs record failed actions too?

**Answer:** Absolutely — failed logins, denied authorizations, rejected privileged commands, and failed data exports are often the most important forensic evidence of an attack or misuse. Audit both success and failure outcomes with actor, target, reason, and source context, while redacting secrets and PII.

## Mistakes to avoid
- Mixing audit events into rotatable application logs with short retention.
- Logging only successful operations and omitting denials/failures.
- Storing credentials or unredacted PII in audit payloads.

## 1-minute sign-off checklist
- [ ] Audit event taxonomy covers authN/authZ, admin, data-access, and business actions.
- [ ] Atomic emission with state change (transaction or outbox); failures audited too.
- [ ] Append-only/tamper-evident store with independent retention and legal hold.
- [ ] Redaction of secrets/PII; encryption and least-privilege RBAC.
- [ ] Completeness monitoring, integrity verification, and restore drills.
