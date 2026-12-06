# THINKSY — PHASE 9: DEPLOYMENT, PRODUCTION & RELEASE MANAGEMENT

## Why This Phase Exists

Thinksy must be operated as a dependable product, not merely as a working development build. This phase establishes the deployment architecture, environment boundaries, release controls and operational practices required to run the browser-first, single-player reasoning game in real-world conditions.

**Phase outcome:** a documented production operating model covering environment separation, hosting, CI/CD, domain and runtime configuration, release governance, observability, backups, recovery, incident response and operational ownership.

**Evidence boundary:** this document defines the operating model and its acceptance evidence. It does not claim that a hosting account, domain, production environment, pipeline, monitoring integration, backup schedule or recovery exercise has been provisioned or executed. Those claims require dated implementation records and verification results.

## What This Phase Establishes

- Development, staging and production environment boundaries.
- Hosting and infrastructure requirements for the Node.js modular monolith and PostgreSQL system of record.
- A repeatable CI/CD path with automated checks, controlled deployment and rollback.
- Domain, TLS, secrets and runtime configuration requirements.
- Release governance, migration safety and post-release verification.
- Logs, metrics, traces, analytics and alerting standards.
- Backup, restore, disaster recovery and data-integrity procedures.
- Incident severity, response, communication and post-incident learning.
- Operational runbooks, ownership and production-readiness criteria.

# 1. Operating Principles

## 1.1 Production Is Distinct

Production is isolated from development and staging in credentials, data, configuration, access and deployment permissions. Production data is not copied into lower environments by default.

## 1.2 Reproducible Releases

A release is a versioned, identifiable application artifact built from a known source revision. Where supported, the same artifact is promoted through environments rather than rebuilt differently for each target.

## 1.3 Safe Change

A release is eligible for production only after required checks pass, database changes are compatible with the rollout strategy, and a rollback or recovery path is documented.

## 1.4 Observable by Design

Production must expose enough signals to determine service availability, critical workflow health, and whether errors or latency have materially changed.

## 1.5 Recovery Is Part of Readiness

A backup is not considered a proven recovery mechanism until restoration has been exercised and restored data validated.

## 1.6 Gameplay Authority Is Preserved

Thinksy's deterministic, server-authoritative game engine remains the sole authority for gameplay outcomes. Infrastructure, analytics and optional integrations do not become alternate authorities.

# 2. Production Architecture and Runtime

## 2.1 Application Shape

The initial operating architecture is a modular monolith: browser frontend, Node.js backend and PostgreSQL as the durable system of record. Microservices, Kubernetes or a distributed job platform are not prerequisites for production readiness.

| Component | Responsibility | Operational requirement |
|---|---|---|
| Browser client | Renders game and submits player actions | Versioned assets, defined caching, client errors observable |
| Node.js application | Authenticates requests, enforces rules and coordinates gameplay | Health checks, structured logs, graceful shutdown |
| PostgreSQL | Durable identity and gameplay state | Restricted access, backups, migration controls, restore verification |
| Hosting / edge | TLS termination, routing and static delivery as applicable | Domain ownership, certificate renewal, deployment configuration |
| Monitoring | Operational health and product behaviour | Separate operational telemetry from product analytics |

```mermaid
flowchart LR
    Player[Player browser] --> Edge[HTTPS / hosting edge]
    Edge --> App[Node.js modular monolith]
    App --> DB[(PostgreSQL)]
    App --> Logs[Logs and metrics]
    App --> Events[Product analytics events]
    Logs --> Monitor[Monitoring and alerts]
    Events --> Analytics[Product analytics]
```

The diagram is a logical model, not evidence that its components have been provisioned.

## 2.2 Runtime Requirements

- Pin and document the supported Node.js LTS and package-manager versions.
- Run as a non-root service identity where supported.
- Define startup, readiness and liveness behaviour appropriate to the hosting platform.
- Handle termination signals and stop accepting new work before exit.
- Set resource limits and request timeouts appropriate to the host.
- Keep hidden challenge rules, session secrets and credentials out of client assets and logs.
- Avoid logging authentication tokens, raw credentials or unnecessary personal data.

# 3. Environment Strategy

| Environment | Purpose | Data | Access and promotion |
|---|---|---|---|
| Development | Local implementation and fast feedback | Synthetic or developer-created | Developer-controlled; no production credentials |
| Staging | Production-like release-candidate verification | Synthetic or anonymised | Restricted; candidate builds only |
| Production | Real traffic and durable state | Live product data | Least privilege; approved deployment path |

Environment-specific configuration and secrets are supplied through platform configuration or a secret manager, never committed to source control. Configuration includes runtime identity, database connection, session/authentication settings, allowed origins, public base URL, telemetry destinations, feature flags and approved integration credentials.

```mermaid
flowchart TD
    Commit[Source change] --> CI[Automated checks]
    CI -->|Pass| Build[Versioned artifact]
    CI -->|Fail| Fix[Correct and resubmit]
    Build --> Stage[Staging deployment]
    Stage --> Verify[Staging verification]
    Verify -->|Pass and approved| Prod[Production deployment]
    Verify -->|Fail| Fix
    Prod --> Observe[Post-release observation]
    Observe -->|Healthy| Complete[Release complete]
    Observe -->|Unhealthy| Recover[Rollback or recovery]
```

Promotion is blocked when required checks fail, the artifact cannot be identified, or the recovery path is unclear.

# 4. Hosting and Infrastructure

## 4.1 Hosting Model

The initial model is a managed Node.js application service with managed PostgreSQL. Provider, region, plan and network topology remain implementation decisions to be confirmed against availability, cost, compliance, operational capability and recovery needs.

## 4.2 Infrastructure Requirements

- HTTPS and managed certificate renewal.
- Private or tightly restricted database connectivity.
- Environment-specific application and database credentials.
- Persistent database storage and a documented backup policy.
- Runtime variables, health checks and controlled restart behaviour.
- Logs and metrics export or platform-native observability.
- Deployment of a known version and reversion to a known-good version.
- Documented quotas, service limits, scaling behaviour and provider escalation path.

Infrastructure configuration should be version-controlled where practical. Secrets must not be stored in infrastructure files or repository history. Manual production changes require a record of purpose, owner, timestamp and reversal procedure.

## 4.3 Capacity and Scaling

Capacity is sized from measured workload and provider limits, not speculative user counts. Scaling decisions use sustained resource pressure, request latency, database saturation and error rates. Horizontal scaling must not rely on process-local state for durable identity or gameplay.

# 5. Domain, TLS and Runtime Configuration

Before public release, verify domain ownership, DNS records, canonical hostname and redirects. The domain is not specified by this document.

- Serve production traffic over HTTPS and redirect HTTP to HTTPS.
- Configure secure cookies and trusted-proxy behaviour consistently with the hosting topology.
- Verify certificate issuance and renewal.
- Set an appropriate Content Security Policy and other security headers.
- Restrict cross-origin access to explicitly approved origins.
- Record service name, region, runtime, build/start commands, health-check path, port, environment variables, secret references, database attachment, scaling and rollback mechanism in the runbook.

Private runtime configuration and internal service details must not be exposed in public responses.

# 6. CI/CD Pipeline

```mermaid
flowchart LR
    Source[Commit / pull request] --> Static[Lint, type and static checks]
    Static --> Unit[Unit tests]
    Unit --> Integration[Integration and API tests]
    Integration --> Security[Dependency and secret checks]
    Security --> Build[Build identifiable artifact]
    Build --> Stage[Deploy to staging]
    Stage --> Smoke[Critical workflow smoke tests]
    Smoke --> Approval[Release approval]
    Approval --> Deploy[Production deployment]
    Deploy --> Verify[Health and release verification]
```

## 6.1 Required Checks

- Formatting, linting and type checks where configured.
- Unit tests for domain rules and deterministic game logic.
- Integration and API contract tests.
- Migration validation against a representative database.
- Dependency vulnerability and secret scanning.
- Build and artifact identification.
- Staging smoke tests for critical user journeys.
- Production post-deployment health checks.

## 6.2 Pipeline Security and Failure

Use narrowly scoped credentials; protect production deployment permissions; prevent untrusted pull-request code from accessing production secrets; review deployment workflow changes; and keep logs free of secrets. Record source revision, artifact, target and outcome.

A failed required check blocks promotion. Failures are assigned, corrected and rerun. Checks are not bypassed solely to meet a release date.

# 7. Database Deployment and Migration Safety

Every schema change is versioned and reviewed, tested against a representative database, and accompanied by a failure and recovery path. Destructive changes are separated from application releases when compatibility requires it.

For incompatible changes, use an expand-and-contract sequence:

1. Add the new schema capability without removing the old one.
2. Deploy code compatible with both representations.
3. Backfill or migrate data and verify integrity.
4. Switch reads and writes to the new representation.
5. Remove the old representation in a later release after verification.

Production checks cover transaction boundaries, uniqueness and ownership constraints, referential integrity, idempotent operations and recovery from interrupted work. Gameplay state remains server-authoritative.

# 8. Release Management

## 8.1 Release Types

| Type | Use | Controls |
|---|---|---|
| Standard | Planned feature, fix or maintenance | Full pipeline and release checklist |
| Hotfix | Urgent production correction | Narrow scope, expedited review, required tests and retrospective |
| Rollback | Revert unacceptable release impact | Known-good artifact and data-compatibility check |
| Configuration-only | Runtime or feature-flag change | Change record, validation and reversal path |

## 8.2 Release Record

Each production release record includes release ID and timestamp, source revision and artifact, change summary, test and staging evidence, migration details, known risks, deployment owner and approver, recovery procedure, and post-release verification outcome.

## 8.3 Release Checklist

- [ ] Required CI checks passed.
- [ ] Staging smoke tests passed.
- [ ] Artifact and source revision are identifiable.
- [ ] Database changes are compatible and reviewed.
- [ ] Configuration and secrets are present in the target environment.
- [ ] Monitoring and alert routing are active.
- [ ] Rollback or recovery path is understood.
- [ ] Release owner and approver are identified.
- [ ] Post-deployment verification is assigned.

A release is complete only after production health checks and critical workflow verification pass, alerts are reviewed, and the release record is updated. Deployment success alone is not proof of product health.

# 9. Deployment Strategies and Rollback

Use the simplest deployment strategy supported by the host that provides safe, verifiable rollback. Rolling, blue-green or canary deployment is adopted only when platform capability and traffic justify the complexity.

Rollback or immediate mitigation is considered when a release causes critical workflow failure, sustained material error or latency increase, data corruption, ownership violations, hidden-rule exposure, database saturation, security/privacy impact or failed acceptance checks.

Application rollback does not automatically reverse database changes. Verify schema compatibility, data transformation impact and whether a forward fix is safer. Preserve relevant logs and release evidence.

# 10. Monitoring and Observability

| Signal | Question answered | Examples |
|---|---|---|
| Metrics | Is the service healthy over time? | Request rate, errors, latency, CPU, memory, DB connections |
| Logs | What happened in an operation? | Request outcome, validation failure, migration or deployment event |
| Traces | Where is time spent? | Application-to-database timing, slow dependency path |
| Product analytics | What are users doing? | Onboarding, match start, experiment and prediction completion |

Operational telemetry and product analytics have separate purposes and access rules. Product analytics must not collect hidden challenge data, session secrets or unnecessary personal information.

The initial dashboard tracks application availability, request rate/error/latency, CPU and memory, restarts, database availability and connection use, authentication/session failures, core workflow success, release version and backup status.

Alerts must be actionable, routed to an owner and tied to a runbook. Thresholds are calibrated from observed baselines; this document does not invent numerical thresholds.

Structured logs include timestamps, severity and safe correlation IDs. Exclude credentials, session tokens, hidden rules and unnecessary user content. Define retention, access and sampling controls, and record deployment, migration, backup and incident events.

# 11. Analytics and Product Telemetry

Each product event has a documented name, purpose, trigger, required properties, privacy classification and owner. Core categories include onboarding, match start, experiment submission, prediction commitment, outcome presentation, completion/abandonment and workflow errors.

Event schemas are versioned. Analytics is not the authoritative source for game state or financial records. Collect only information needed for product decisions and support; define retention, deletion and access practices before production use.

# 12. Backup, Restore and Disaster Recovery

## 12.1 Backup Policy

The policy specifies backup method and schedule, retention, storage location, encryption, access controls, point-in-time recovery availability, job monitoring and failure escalation. Actual values are selected based on data criticality, provider capability and cost.

## 12.2 Recovery Objectives

- **RPO:** maximum tolerable data loss expressed as time.
- **RTO:** target time to restore service after disruption.

RPO and RTO values must be approved and tested; they are not invented here.

## 12.3 Restore Verification

A restore exercise checks database startup, schema consistency, representative records, ownership relationships, application connectivity and critical gameplay workflows. Record the date, source backup, duration, discrepancies and corrective actions.

```mermaid
flowchart TD
    Detect[Detect service or data incident] --> Assess[Assess scope and integrity]
    Assess --> Contain[Contain impact and preserve evidence]
    Contain --> Decide{Recovery path}
    Decide -->|Application issue| App[Rollback or redeploy]
    Decide -->|Database recovery| DB[Restore or point-in-time recovery]
    App --> Verify[Verify health, data and workflows]
    DB --> Verify
    Verify -->|Pass| Resume[Resume service and communicate]
    Verify -->|Fail| Escalate[Continue recovery and escalate]
    Resume --> Review[Post-incident review]
    Escalate --> Review
```

# 13. Incident Management

```mermaid
flowchart LR
    Alert[Alert or report] --> Triage[Classify impact and severity]
    Triage --> Lead[Assign incident lead]
    Lead --> Mitigate[Contain and mitigate]
    Mitigate --> Recover[Restore service]
    Recover --> Verify[Verify recovery]
    Verify --> Communicate[Update stakeholders]
    Communicate --> Review[Post-incident review]
    Review --> Actions[Track corrective actions]
```

| Severity | Definition | Response posture |
|---|---|---|
| SEV-1 | Broad outage, severe data-integrity risk or critical security/privacy incident | Immediate coordinated response and frequent updates |
| SEV-2 | Major workflow degradation or sustained material impact | Prompt owner assignment and active mitigation |
| SEV-3 | Limited impact with workaround | Prioritised normal response |
| SEV-4 | Minor defect or low-impact concern | Planned correction |

Severity is based on user impact, data risk and urgency, not alert count alone.

Incident records capture detection time, impact, affected workflows, severity, lead, timeline, actions, communications, recovery verification, findings and follow-up owners. Post-incident reviews identify contributing conditions and concrete corrective actions with owners and due dates.

# 14. Reliability and Service Objectives

Define service-level indicators and objectives only after user impact and measurement method are clear. Candidate indicators include availability, critical workflow success, request latency, database availability/transaction errors and recovery performance against approved RTO/RPO.

Targets are approved operating decisions, not measured results. Do not publish reliability claims before a sufficient measurement window. Review trends and turn recurring operational problems into owned engineering work.

# 15. Security and Access Operations

- Apply least privilege to hosting, database, source control and monitoring.
- Use individual accounts, not shared administrator credentials.
- Protect production deployment and secret-management permissions.
- Review access after role changes and on a defined cadence.
- Record emergency access and review its use.
- Store secrets in an approved secret manager or hosting platform; rotate when required and revoke when no longer needed.
- If a secret is exposed, revoke/rotate it, assess impact, preserve evidence and record the incident.
- Review runtime patches, dependencies, TLS/domain renewal, security alerts and production log redaction.

# 16. Operational Runbooks

Required runbooks include:

| Runbook | Minimum contents |
|---|---|
| Deploy a release | Preconditions, artifact, steps, verification and rollback |
| Roll back a release | Trigger, known-good version, data compatibility and verification |
| Restart application | Safe restart, impact and health checks |
| Database migration | Backup consideration, execution, verification and failure path |
| Restore database | Backup selection, restore, integrity checks and escalation |
| Elevated errors | Dashboard, logs, triage and mitigation |
| Database saturation | Diagnosis, safe mitigation and escalation |
| Security incident | Containment, credential rotation, evidence and communications |
| Domain/certificate issue | DNS/TLS checks, renewal and provider escalation |
| Provider outage | Impact assessment, status communication and recovery validation |

Runbooks must be executable by an authorised operator who was not the original author. Sensitive values stay out of the document.

# 17. Operational Ownership and Cadence

Assign owners for application operations, database operations, release approval, incident leadership, security escalation and user communication. One person may hold multiple roles, but responsibilities remain explicit.

The operations cadence covers production health and alerts, release outcomes, unresolved defects, backup status and restore exercises, dependency/runtime updates, incident actions, and infrastructure/telemetry costs. Record cadence and owners in the operations calendar or runbook.

# 18. Production Readiness and Acceptance

## 18.1 Readiness Checklist

- [ ] Development, staging and production are separated.
- [ ] Runtime, hosting and database configuration are documented.
- [ ] Domain, HTTPS and security headers are verified.
- [ ] Secrets and production access follow least privilege.
- [ ] CI/CD checks and deployment permissions are configured.
- [ ] Staging verification and production smoke tests are executable.
- [ ] Migration and rollback/recovery procedures are documented.
- [ ] Monitoring, logging, alerting and release annotations are active.
- [ ] Analytics events are reviewed for privacy and correctness.
- [ ] Backup policy is configured and a restore exercise is recorded.
- [ ] Incident response and escalation contacts are documented.
- [ ] Required runbooks are available.
- [ ] Critical workflows pass in the target production configuration.
- [ ] Open risks are documented and accepted by the accountable owner.

## 18.2 Acceptance Evidence

Evidence includes configuration records, pipeline runs, deployment logs, test reports, dashboard exports, alert tests, backup job records, restore results, runbooks and release approvals. A checklist without supporting evidence is not proof that a control is operational.

# 19. Risks and Mitigations

| Risk | Potential impact | Mitigation |
|---|---|---|
| Environment drift | Staging fails to represent production | Version configuration and document differences |
| Unsafe schema change | Data loss or incompatible state | Migration review, compatibility sequencing and recovery plan |
| Partial deployment | Outage or inconsistent release | Identifiable artifacts, health checks and rollback decision |
| Missing observability | Slow detection and diagnosis | Dashboards, actionable alerts and release annotations |
| Unverified backups | Recovery failure | Restore exercises and integrity checks |
| Excessive access | Exposure or accidental change | Least privilege and access reviews |
| Sensitive data in logs | Privacy/security incident | Logging rules, redaction and retention controls |
| Provider dependency | Outage or constrained recovery | Document limits, escalation and recovery options |
| Knowledge concentrated in one operator | Slow or unsafe response | Maintained runbooks and cross-operator exercises |
| Cost growth | Unplanned operating expense | Budget alerts, resource reviews and telemetry retention controls |

# 20. Execution Sequence

1. Confirm runtime, hosting and database provider choices.
2. Establish environment separation, access controls and secret handling.
3. Configure domain, TLS and runtime settings.
4. Implement CI checks, artifact creation and staging deployment.
5. Add release records, production promotion and rollback controls.
6. Configure monitoring, structured logs, analytics and alert routing.
7. Configure database backups and perform a restore exercise.
8. Complete incident response and operational runbooks.
9. Execute production-readiness checks and critical workflow verification.
10. Approve production release only when required evidence is available.

This is the implementation order; it does not imply that the steps have already been executed.

# 21. Final Operational Decision

Thinksy is ready for production only when its deployment path is repeatable, environment and access boundaries are verified, critical workflows are observable, data can be recovered within approved objectives, and an accountable operator can respond to release failure or service disruption using documented procedures.

A successful deploy is one event. Production readiness is the demonstrated ability to deploy, observe, protect, recover and maintain the product repeatedly.

# 22. Glossary

- **CI/CD:** Continuous Integration and Continuous Delivery/Deployment.
- **Environment:** Separately configured runtime such as development, staging or production.
- **Artifact:** Versioned build output associated with a source revision.
- **Observability:** Ability to infer system behaviour from metrics, logs and traces.
- **RPO:** Recovery Point Objective; maximum tolerable data loss expressed as time.
- **RTO:** Recovery Time Objective; target time to restore service.
- **Runbook:** Step-by-step operational procedure.
- **Rollback:** Reverting to a previous known-good application version or configuration.
- **Restore exercise:** Test demonstrating that backup data can be restored and validated.
- **SLO:** Service-Level Objective; approved target for a measured service indicator.
- **SEV:** Incident severity classification.

# 23. References and Governing Practices

Implementation must use current authoritative documentation for the selected hosting provider, Node.js runtime, PostgreSQL version, CI/CD platform, domain registrar and monitoring systems. Applicable practices include least privilege, secure configuration management, controlled change, backup verification, incident response and privacy-aware telemetry.

Provider-specific configuration and compliance obligations must be confirmed during implementation. This document does not assert a certification, audit outcome or compliance status.
