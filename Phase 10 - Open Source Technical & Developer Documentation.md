# THINKSY — PHASE 10: OPEN SOURCE, TECHNICAL & DEVELOPER DOCUMENTATION

## Why This Phase Exists

Thinksy must be independently understandable, accessible, reproducible and maintainable by developers and external contributors. Phase 10 establishes the documentation system that explains the product, its architecture, how to configure and run it, how to work with its interfaces, and how contributors can propose and deliver changes safely.

The documentation is designed around the established product direction: a browser-first, single-player intellectual reasoning game; a deterministic, server-authoritative gameplay engine; a Node.js modular monolith; and PostgreSQL as the intended durable system of record.

**Phase outcome:** a coherent developer documentation set, documentation ownership model, contribution and licensing decision requirements, and a verification standard for keeping instructions aligned with the codebase.

**Evidence boundary:** this document defines the documentation architecture and required contents. It does not claim that repository files have been created, that setup instructions have been executed on a clean machine, that API endpoints have been verified against source, or that a license has been legally selected. Repository-specific facts must be confirmed against the actual code and project decisions.

## What This Phase Establishes

- A documentation structure and source-of-truth hierarchy.
- README and product overview requirements.
- Problem statement, architecture and code-structure documentation.
- Installation, environment configuration and local setup guidance.
- API documentation and usage-example standards.
- License, contribution, support and maintainer decision requirements.
- Troubleshooting, known limitations and release-note practices.
- Developer resources, documentation testing and maintenance controls.

# 1. Documentation Principles

## 1.1 Documentation Must Match the Product

Documentation describes implemented behaviour, not intended architecture as if it were already deployed. Planned or conditional capabilities are labelled accordingly.

## 1.2 One Source of Truth

Each fact has a canonical home. The README gives the short orientation and links to detailed guides; it does not duplicate every technical procedure.

## 1.3 Reproducibility

A developer following the setup guide should be able to identify prerequisites, configure the environment, start the application, run checks and diagnose common failures. These steps are not considered verified until tested against the actual repository on a clean environment.

## 1.4 Explicit Uncertainty

Unconfirmed commands, API routes, environment variables, database migration procedures, license terms and deployment details are marked for verification. They are not filled in with plausible-looking guesses.

## 1.5 Security by Documentation

Docs must not contain secrets, private challenge rules, personal data, production credentials or instructions that bypass authorization, ownership checks or server-side validation.

## 1.6 Contribution-Friendly, Not Contribution-Theatre

Contribution pathways, review expectations and governance are documented only to the extent they have been decided and can be maintained. A public repository is not assumed to be open source until a valid license is selected and applied.

# 2. Documentation Information Architecture

## 2.1 Proposed Documentation Set

| Document | Purpose | Canonical contents |
|---|---|---|
| `README.md` | First-time orientation | Product, status, quick start, links, support |
| `docs/product-overview.md` | Explain the product and user problem | Product concept, intended audience, core loop, boundaries |
| `docs/architecture.md` | Explain system design | Components, boundaries, data flow, security and key decisions |
| `docs/setup.md` | Get a local environment running | Prerequisites, install, config, database, run and test |
| `docs/configuration.md` | Explain runtime configuration | Variable names, purpose, required/optional status and safe examples |
| `docs/api/` | Describe supported interfaces | Routes, schemas, auth, errors, examples and versioning |
| `docs/codebase-tour.md` | Help developers navigate source | Directory map and responsibility of modules |
| `CONTRIBUTING.md` | Explain how to propose changes | Issues, branches, tests, reviews and submission expectations |
| `LICENSE` | State legal permissions and restrictions | Selected license text, applied correctly |
| `SECURITY.md` | Explain responsible vulnerability reporting | Private reporting route and response expectations |
| `SUPPORT.md` | Direct users and contributors | Where to ask questions and report problems |
| `CHANGELOG.md` | Track user-visible changes | Versioned release notes and migration notes |
| `docs/troubleshooting.md` | Resolve common setup and runtime failures | Symptoms, causes to check, diagnostics and safe fixes |
| `docs/known-limitations.md` | State current constraints | Confirmed limitations, workarounds and status |
| `docs/decisions/` | Preserve significant technical choices | Context, decision, alternatives and consequences |

The exact filenames and repository layout are to be reconciled with the current repository before files are added or renamed.

## 2.2 Navigation and Reader Paths

```mermaid
flowchart TD
    Start[README] --> User[Understand Thinksy]
    Start --> Dev[Set up development]
    Start --> Contrib[Contribute]
    User --> Overview[Product overview]
    User --> Architecture[Architecture]
    Dev --> Setup[Setup guide]
    Setup --> Config[Configuration]
    Setup --> Test[Run tests and checks]
    Dev --> API[API reference]
    Contrib --> Guidelines[Contribution guide]
    Contrib --> Security[Security reporting]
    All[All docs] --> Release[Release notes and known limitations]
```

Each page links to the next likely task and back to the main documentation entry point.

# 3. Project README

## 3.1 README Purpose

The README is the repository's first orientation page. It must quickly answer: What is Thinksy? What can a user or developer do with it? What is the current project status? How can a developer run it? Where are the deeper docs?

## 3.2 README Required Sections

1. Project name and concise description.
2. Product overview and core reasoning-game loop.
3. Current project status, clearly distinguishing prototype, development and production status.
4. Core capabilities and explicit non-goals.
5. Architecture summary and link to the architecture document.
6. Prerequisites and verified quick-start instructions.
7. Configuration and test commands.
8. Documentation index.
9. Contribution and issue-reporting links, if those pathways are enabled.
10. License statement that matches the actual `LICENSE` file.
11. Security reporting instructions.
12. Maintainer or contact information, only when confirmed.

## 3.3 README Quality Rules

- Put the verified quick start near the top.
- Keep detailed configuration and API specifications in their canonical documents.
- Use relative links that work from the repository.
- Avoid unsupported claims such as “production-ready,” “secure,” “fully tested” or “open source.”
- Do not show secrets or real credentials in examples.
- Add a last-verified or documentation-version marker only if it can be maintained reliably.

# 4. Product Overview and Problem Statement

## 4.1 Product Description

Thinksy is a browser-first, single-player intellectual reasoning game. The player investigates a deterministic system by testing inputs, observing outputs, comparing evidence, inferring a hidden rule and committing a prediction.

The overview explains the player experience without exposing private challenge rules or implying that optional AI tools determine authoritative gameplay outcomes.

## 4.2 Problem Statement

The product overview should describe the user problem in concrete terms: people need a structured way to practise reasoning from evidence, form hypotheses, test them and learn from outcomes. The document must distinguish this product thesis from validated user-research findings unless research evidence is available.

## 4.3 Core Loop

```mermaid
flowchart LR
    Challenge[Receive challenge] --> Experiment[Choose an input]
    Experiment --> Observe[Observe output]
    Observe --> Compare[Compare evidence]
    Compare --> Infer[Infer the hidden rule]
    Infer --> Predict[Commit a prediction]
    Predict --> Feedback[Receive outcome and feedback]
```

The product overview should also identify the intended audience, supported platform, session model, accessibility considerations and current product limitations once those details are confirmed.

# 5. Architecture Documentation

## 5.1 Architecture Document Contents

The architecture guide documents:

- Product and system context.
- Browser client, backend and persistence boundaries.
- Modular monolith responsibilities.
- Deterministic, server-authoritative gameplay.
- Challenge and hidden-data separation.
- Identity and session handling.
- Match, round, experiment and prediction lifecycle.
- API and persistence boundaries.
- Security and privacy controls.
- Observability and operational dependencies.
- Key architectural decisions and deferred complexity.

## 5.2 System Context

```mermaid
flowchart LR
    Player[Player] --> Browser[Browser client]
    Browser --> API[Application API]
    API --> Engine[Deterministic game engine]
    API --> Identity[Identity and session services]
    Engine --> Store[(PostgreSQL system of record)]
    Identity --> Store
```

This is a conceptual architecture diagram. The final repository documentation must verify actual module boundaries, request paths and persistence implementation.

## 5.3 Architecture Decision Records

Significant decisions are recorded with:

- Identifier and title.
- Status and date.
- Context and constraints.
- Decision.
- Alternatives considered.
- Consequences and trade-offs.
- Related decisions and implementation references.

Do not retroactively describe an unapproved proposal as an accepted decision.

# 6. Code Structure and Repository Tour

## 6.1 Codebase Tour

The codebase guide maps real repository paths to responsibilities. It explains where to find the frontend, server entry point, domain/game engine, persistence layer, API handlers, tests, configuration and documentation.

**Repository-specific directory paths are intentionally not invented here.** The final map must be generated or reviewed against the actual source tree.

## 6.2 Module Documentation Standard

For each important module, document:

- Responsibility and non-responsibilities.
- Public interfaces.
- Dependencies and dependency direction.
- Important invariants.
- Relevant tests.
- Configuration or data dependencies.
- Safe extension points.

## 6.3 Architecture Boundaries

Document and enforce the following intended boundaries:

- Gameplay rules are deterministic and server-authoritative.
- Client input is untrusted and validated by the server.
- Hidden challenge data is not exposed through public responses or logs.
- Persistence is the durable source of state.
- Analytics does not become authoritative gameplay state.
- Optional AI assistance, if later approved, cannot bypass deterministic validation or human approval for challenge authoring.

# 7. Installation and Local Setup

## 7.1 Setup Guide Requirements

The setup guide must list supported operating systems or environments, required runtime versions, package manager, database requirements, required external accounts, expected setup time only if measured, and any known platform-specific caveats.

## 7.2 Setup Sequence

```mermaid
flowchart TD
    Clone[Obtain repository] --> Prereq[Check prerequisites]
    Prereq --> Install[Install dependencies]
    Install --> Config[Create local configuration]
    Config --> DB[Start or connect local database]
    DB --> Migrate[Apply verified migrations or setup steps]
    Migrate --> Start[Start application]
    Start --> Smoke[Run health and critical workflow checks]
    Smoke --> Tests[Run test suite]
```

The exact shell commands, package scripts, migration commands and database setup steps must be copied from and tested against the current repository. This document intentionally does not provide guessed commands.

## 7.3 Clean-Environment Verification

Before setup instructions are marked verified:

1. Use a clean checkout or disposable environment.
2. Follow the guide exactly as written.
3. Confirm prerequisites and versions.
4. Execute each command in order.
5. Confirm application startup and critical workflow access.
6. Run the documented tests.
7. Record platform, date, source revision and any deviations.
8. Update the guide for any undocumented prerequisite or failure.

# 8. Environment Configuration

## 8.1 Configuration Reference

The configuration guide lists every supported environment variable or configuration key with:

| Field | Required documentation |
|---|---|
| Name | Exact case-sensitive key from source |
| Purpose | What behaviour it controls |
| Required | Whether startup or a feature requires it |
| Example | Safe, non-secret example value |
| Default | Actual default, or “none” |
| Environment | Development, staging, production or all |
| Sensitive | Whether it is a secret or personal-data-bearing value |
| Validation | Accepted format and failure behaviour |

Exact variable names and defaults must be extracted from the implementation. Do not invent keys such as database URLs, session secrets or OAuth values and present them as current configuration.

## 8.2 Secret Handling

- Provide a safe local example file only when supported by the repository.
- Keep real `.env` files and secrets out of version control.
- Document how to create and rotate local credentials.
- Explain which configuration belongs only in deployment settings.
- Never include real production values in examples or screenshots.

# 9. API Documentation

## 9.1 API Reference Requirements

The API reference must be generated from or checked against the implemented API. For each endpoint, document:

- HTTP method and exact path.
- Purpose and lifecycle context.
- Authentication and authorization requirements.
- Request parameters, headers and body schema.
- Successful response schema and status code.
- Error responses and status codes.
- Validation, ownership and idempotency behaviour.
- Rate limits, if implemented.
- Example request and response using synthetic data.
- Versioning and compatibility policy.

## 9.2 API Documentation Safety

Do not publish hidden challenge data, internal-only routes, secrets, production identifiers or examples that bypass authentication. Explain that client-supplied values are untrusted and that authoritative game state is validated server-side.

## 9.3 OpenAPI

If the API is suitable for OpenAPI, maintain a machine-readable specification alongside the human reference and validate it in CI. Do not claim an OpenAPI file exists until one is added and checked against the implementation.

# 10. Usage Examples and Developer Recipes

Examples should demonstrate common tasks without depending on private data:

- Starting a local development instance.
- Creating or using a local test identity, if supported.
- Starting a match or challenge through the documented interface.
- Submitting an experiment and interpreting the response.
- Committing a prediction and handling the result.
- Running a focused test.
- Diagnosing a failed request using safe correlation information.

Each example identifies prerequisites, uses synthetic values, shows expected output and explains common failure cases. Examples are verified against the current code before being labelled runnable.

# 11. Licensing and Open-Source Readiness

## 11.1 License Is a Deliberate Decision

A repository is not open source merely because it is publicly visible. Open-source readiness requires an explicit license decision, a correctly applied license file and review of third-party dependency and asset obligations.

## 11.2 Required Decisions

Before public contribution is enabled, confirm:

- The chosen license and rights holder.
- Whether all project code and assets can be licensed under it.
- Third-party dependency license compatibility.
- Attribution and notice requirements.
- Treatment of trademarks, branding and product names.
- Whether contributions require a Contributor License Agreement or Developer Certificate of Origin.
- Whether the repository is public, private or selectively accessible.

No license is selected by this document. Legal review may be appropriate depending on ownership and distribution plans.

## 11.3 License Documentation

The README license statement must match the actual license file. Do not add a generic “MIT” or other license label as a placeholder that could be mistaken for a legal grant.

# 12. Contribution Guidelines

## 12.1 Contribution Path

A contribution guide explains how to:

1. Check existing issues and documentation.
2. Open a discussion or issue before large changes.
3. Create a focused branch from the documented base.
4. Make a scoped change and add or update tests.
5. Run formatting, linting and tests.
6. Update relevant documentation and release notes.
7. Submit a pull request with context, verification and risk notes.
8. Respond to review and maintain the change until accepted or closed.

Branch naming, commit conventions, required reviewers and merge policy must match the repository's actual governance.

## 12.2 Pull Request Expectations

A pull request should include:

- Problem and intended outcome.
- Summary of changes.
- Tests and checks run, with honest results.
- Screenshots or recordings for meaningful UI changes, where useful.
- API, database, security, privacy or compatibility impact.
- Documentation and release-note updates.
- Known limitations or follow-up work.

## 12.3 Code of Conduct and Maintainer Governance

If external contributions are invited, publish a code of conduct, explain how concerns are reported, and identify the maintainers or governance process. Do not invent named maintainers or promise response times without agreement.

# 13. Security, Support and Developer Resources

## 13.1 Security Reporting

A security policy provides a private reporting channel, scope, information to include, and expectations for acknowledgement and disclosure. Vulnerability reports must not be directed to public issue trackers when doing so could expose users.

The actual security contact and response commitments must be confirmed before publication.

## 13.2 Support

Support documentation distinguishes product questions, reproducible bugs, feature requests and security reports. It links to the correct channel and asks reporters to avoid sharing secrets or personal data.

## 13.3 Developer Resources

The developer resource index may include:

- Architecture and decision records.
- API reference and schemas.
- Setup and configuration guides.
- Test and quality instructions.
- Release notes and known limitations.
- Security and contribution policies.
- Dependency and runtime documentation.
- Relevant external standards and official vendor documentation.

Links are checked for validity and relevance before release.

# 14. Troubleshooting

## 14.1 Troubleshooting Entry Format

Each entry contains the symptom, likely causes to check, safe diagnostic steps, resolution, verification and escalation path. Avoid presenting guesses as certain root causes.

## 14.2 Initial Troubleshooting Categories

- Runtime or package-manager version mismatch.
- Dependency installation failure.
- Missing or invalid environment configuration.
- Database unavailable or connection rejected.
- Migration mismatch or schema drift.
- Port conflict or application startup failure.
- Authentication/session configuration issue.
- API validation or authorization error.
- Test failure caused by environment assumptions.
- Browser compatibility or cached asset issue.

The final guide must include only failure modes observed in the project or clearly labelled as diagnostic possibilities.

# 15. Known Limitations and Non-Goals

## 15.1 Limitations Register

Each limitation records:

- Description and user/developer impact.
- Scope and conditions.
- Workaround, if one exists.
- Status and owner.
- Related issue or decision.
- Date last reviewed.

## 15.2 Distinguish Limitations from Roadmap

A known limitation is a confirmed current constraint. A roadmap idea is not a limitation and must not be represented as a committed delivery. The documentation must preserve the product boundary that AI is not required for authoritative gameplay unless a future approved decision changes it.

# 16. Release Notes and Versioning

## 16.1 Release Notes

Release notes describe user-visible changes, fixes, compatibility changes, migrations, known issues and upgrade steps. They must not expose sensitive implementation details or claim features that are not included in the release.

## 16.2 Versioning Policy

Choose and document a versioning convention that matches the distribution model. If semantic versioning is adopted, define what constitutes a breaking API or configuration change. The policy is not assumed until the project adopts it.

## 16.3 Documentation Changes

Documentation changes ship with the code or decision that makes them necessary. Release notes identify required operator or developer action when a change affects setup, configuration, data or API usage.

# 17. Documentation Quality and Maintenance

## 17.1 Documentation Checks

Automate what is practical:

- Markdown linting and formatting.
- Link validation for local and external links.
- Code-block syntax checks where supported.
- OpenAPI schema validation, if maintained.
- Example and setup-command checks, where safe.
- Documentation build or site validation, if a docs site exists.
- Secret scanning for documentation and example files.

## 17.2 Review Triggers

Review documentation when:

- Architecture or module boundaries change.
- Runtime, package manager or setup process changes.
- Configuration keys or defaults change.
- API routes, schemas or auth behaviour change.
- Database migration or recovery procedures change.
- License, contribution or support policies change.
- A release introduces a user-visible change or known limitation.
- A reported documentation defect reveals a reproducibility gap.

## 17.3 Ownership

Assign a documentation owner for the index and contribution policy, and technical owners for setup, API, architecture and operational documents. Ownership may be combined in a small team, but each canonical page must have a responsible reviewer.

# 18. Acceptance Criteria and Evidence

Phase 10 documentation is considered ready when:

- [ ] README accurately describes the product and links to canonical guides.
- [ ] Product overview explains the problem, core loop and product boundaries.
- [ ] Architecture documentation matches implemented boundaries or labels future design clearly.
- [ ] Codebase tour uses verified repository paths.
- [ ] Setup instructions pass a clean-environment walkthrough.
- [ ] Configuration reference matches exact implementation keys and defaults.
- [ ] API reference is checked against the implementation and uses safe examples.
- [ ] License decision is confirmed and the correct license file is present before claiming open-source status.
- [ ] Contribution, security and support paths are real and maintained.
- [ ] Troubleshooting entries are evidence-based and safe.
- [ ] Known limitations are current and distinguish facts from roadmap.
- [ ] Release-note and versioning conventions are documented.
- [ ] Links, examples and documentation checks pass.
- [ ] Owners and review triggers are assigned.

Acceptance evidence includes the source revision, clean setup record, test output, API/schema validation, link-check results, license decision record and documentation review. A checklist alone does not prove the underlying work was performed.

# 19. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Docs drift from source | Failed setup or incorrect integration | Update docs with code; assign owners; run checks |
| Guessed commands or API details | Wasted developer time and unsafe usage | Verify against source and test examples |
| Unclear license | Legal uncertainty and blocked contributions | Confirm rights and apply an explicit license |
| Secrets in docs | Security exposure | Secret scanning and safe synthetic examples |
| Missing contribution process | Unclear expectations and maintainer burden | Publish scope, review and governance rules |
| Overstated project maturity | Misleading adopters and contributors | Label current status and evidence precisely |
| Hidden challenge data exposed | Gameplay integrity loss | Review examples and docs for private rule leakage |
| Broken links or stale resources | Reduced usability | Automated link checks and periodic review |

# 20. Implementation Sequence

1. Inspect the actual repository and inventory existing documentation.
2. Confirm project status, product wording, license intent and contribution model.
3. Create or reconcile the documentation index and README.
4. Verify architecture and codebase documentation against source.
5. Write and clean-test installation and configuration instructions.
6. Generate or verify API documentation and examples.
7. Confirm license, security reporting, support and contribution pathways.
8. Add troubleshooting, known limitations and release-note practices.
9. Add documentation checks to the quality pipeline.
10. Review all docs against the same source revision and record acceptance evidence.

This is the implementation sequence, not a claim that these steps have already been executed.

# 21. Final Documentation Decision

Thinksy's developer documentation is ready when a new developer can understand the product, identify the real architecture, reproduce the local setup, use documented interfaces safely, diagnose common issues and submit a contribution without relying on undocumented personal knowledge.

External contributors should be invited only after the license, contribution expectations, security reporting route and maintainer responsibilities are confirmed.

# 22. Glossary

- **API:** Application Programming Interface.
- **ADR:** Architecture Decision Record.
- **CI:** Continuous Integration.
- **Contributor License Agreement (CLA):** Agreement governing rights associated with contributed work.
- **DCO:** Developer Certificate of Origin.
- **Open source:** Software distributed under a license meeting the applicable open-source definition; public repository access alone is insufficient.
- **Source of truth:** Canonical location for a specific fact or procedure.
- **Synthetic data:** Artificial test data that does not represent a real person or production record.
- **Server-authoritative:** The server validates and determines the authoritative state and outcome.
- **Technical limitation:** A confirmed constraint in the current implementation.

# 23. References and Governing Practices

Use current official documentation for the selected Node.js runtime, PostgreSQL version, package manager, web platform, testing tools and any API specification format adopted by the project. Licensing and open-source claims must be based on the actual selected license and applicable rights.

This document does not assert that a repository is publicly available, that an open-source license has been applied, that contributor governance is active, or that documentation has passed clean-environment verification.
