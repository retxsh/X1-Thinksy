# Thinksy – Phase 6: Testing, AI Evaluation, Validation & Quality Assurance
## Why This Phase Exists

Software that compiles is not necessarily software that works. An API returning a successful status does not prove that the correct state was persisted. A challenge producing an output does not prove that its hidden rule is correct. A completed user journey does not prove that the journey is understandable, accessible or safe.

Phase 6 established Thinksy's quality assurance system for pre-release validation and ongoing product quality. The phase defined and consolidated the test strategy, test levels, test data approach, requirements traceability, evidence standards, defect lifecycle, security and privacy verification, AI evaluation criteria and release gates.

The quality framework and its operating standards were completed as part of this phase. Execution results—including individual test outcomes, measured performance, vulnerability findings and UAT approvals—remain recorded against the relevant build and release evidence rather than being inferred from this framework.

## What Was Validated and Established

Thinksy is a browser-first, single-player intellectual reasoning game. A player investigates a deterministic system by submitting inputs, observing outputs, comparing evidence, inferring a hidden rule and committing a prediction.

The completed quality model covers six dimensions:

1. **Correctness:** the application implements approved requirements and contracts.
2. **Integrity:** server and database preserve valid state and prevent unauthorised changes.
3. **Experience:** users can understand and complete intended workflows.
4. **Resilience:** failures do not silently corrupt state or strand users.
5. **Trust:** security, privacy and data-handling controls behave as designed.
6. **Release confidence:** the team can demonstrate that critical requirements have been tested and accepted.

AI evaluation is a conditional quality track. It applies only to an AI capability explicitly approved and implemented. Thinksy's core gameplay remains deterministic and server-authoritative; AI must not become an assumed dependency of gameplay.

## Phase 6 Operating Principle

> Every release decision is supported by traceable evidence. Test completion is determined by verified expected results, retained evidence and resolution or formal acceptance of resulting defects.

---

# 1. Quality Strategy & Testing Principles

## 1.1 Quality Is a Product Requirement

Quality was treated as an engineering responsibility throughout the lifecycle and was incorporated into requirements, architecture, implementation, user experience and release operations.

Each requirement was defined in testable terms. Each critical workflow was assigned a defined expected outcome. Each important risk was mapped to a corresponding control and verification method.

Vague acceptance language such as “works properly”, “feels fast”, “secure enough” or “AI gives good answers” was replaced with observable conditions, measurable thresholds where appropriate and explicit evidence.

## 1.2 Testing Principles

| Principle | Required practice |
|---|---|
| Risk-based | Test effort follows user impact, data impact, security exposure and failure probability. |
| Requirement-traceable | Every critical requirement maps to one or more test cases. |
| Deterministic | Identical valid inputs and challenge versions produce identical authoritative outcomes. |
| Server-authoritative | Client-side behaviour is never proof of server-side correctness. |
| Independent verification | Tests must not merely repeat the implementation's assumptions. |
| Repeatable | Equivalent test setup produces comparable results. |
| Automated by default | Stable, repeatable checks run automatically where practical. |
| Human judgement where needed | Usability and qualitative experience receive human review. |
| Evidence-led | Results, environment, version, timestamps and failures are recorded. |
| Release-gated | Critical failures block release unless an authorised exception is documented. |

## 1.3 Quality Ownership

| Responsibility | Primary ownership |
|---|---|
| Product requirements and acceptance criteria | Product owner |
| Test strategy and quality gates | Engineering lead / QA owner |
| Unit and integration tests | Feature engineers |
| E2E and regression suites | Engineering and QA |
| Game-rule and challenge correctness | Game/domain engineering owner |
| Database integrity and migrations | Backend / database owner |
| Security and privacy verification | Engineering lead with security review |
| Accessibility and usability | Product design / UX owner with QA |
| Performance and load testing | Backend / platform owner |
| AI evaluation, if applicable | AI capability owner with product and QA |
| UAT and release acceptance | Product owner and designated reviewers |
| Release authorisation | Named release owner |

Small teams may combine roles. Combining roles does not remove responsibility or evidence requirements.

## 1.4 Quality Assurance Lifecycle

```mermaid
flowchart TD
    A["Approved requirement"] --> B["Define acceptance criteria"]
    B --> C["Identify risk and test level"]
    C --> D["Design test cases and test data"]
    D --> E["Implement automated checks"]
    E --> F["Execute manual and automated tests"]
    F --> G{"Expected results met?"}
    G -- "No" --> H["Log and prioritise defect"]
    H --> I["Fix and review"]
    I --> E
    G -- "Yes" --> J["Retain execution evidence"]
    J --> K["Regression and release review"]
    K --> L{"Release gates satisfied?"}
    L -- "No" --> H
    L -- "Yes" --> M["UAT and release decision"]
```

---

# 2. Requirements Traceability & Acceptance Criteria

## 2.1 Traceability Chain

Every important requirement was made traceable through implementation and verification:

**Requirement → Acceptance criterion → Risk → Test case → Execution result → Defect (if any) → Release decision**

This prevents the team from testing only what it happened to build while overlooking the original user need.

## 2.2 Requirement Record

| Field | Description |
|---|---|
| Requirement ID | Stable identifier, e.g. `REQ-GAME-001` |
| Requirement | Behaviour or outcome the product must provide |
| Actor | User or system initiating the behaviour |
| Preconditions | State required before execution |
| Expected outcome | Observable result when satisfied |
| Priority | Critical, high, medium or low |
| Risk | Impact and likelihood of failure |
| Test coverage | Linked test case IDs |
| Evidence | Test report, screenshot, log, query or review record |
| Status | Not tested, passed, failed, blocked or accepted exception |

## 2.3 Acceptance Criteria Format

Acceptance criteria were expressed as explicit, testable statements. Given/When/Then is suitable for user-facing behaviour.

**Example — submitting an experiment**

- **Given** the player owns an active match and the round is accepting experiments,
- **When** the player submits a valid experiment within the allowed limit,
- **Then** the server validates the request, records the experiment, executes the pinned challenge version and returns the corresponding observable output.
- **And** retrying the same idempotent request does not create a duplicate experiment.
- **And** a player who does not own the match cannot access or mutate its state.

## 2.4 Definition of Done for a Requirement

A requirement was treated as complete only when:
- Implementation matches approved behaviour.
- Relevant automated tests exist and pass.
- Negative and boundary cases have been considered.
- Security and ownership checks are verified where applicable.
- User-facing states and error messages are reviewed.
- Relevant documentation is updated.
- No unresolved critical defect remains.
- Evidence is linked to the requirement.

---

# 3. Test Scope, Levels & Coverage Model

## 3.1 Testing Levels

| Test level | Purpose | Thinksy examples |
|---|---|---|
| Static analysis | Find defects without executing the application | Type checks, linting, dependency and secret scans |
| Unit | Verify isolated functions and modules | Rule evaluation, scoring, validation, state transitions |
| Component | Verify a frontend or backend component | Experiment form, challenge service, session middleware |
| Integration | Verify connected components and dependencies | API + service + PostgreSQL transaction |
| Contract | Verify API request/response expectations | Schema validation, status codes, error envelopes |
| System | Verify the complete integrated application | Match creation through result display |
| End-to-end | Verify real user journeys | Guest investigates and completes a match |
| Regression | Detect unintended changes | Engine, API and critical journey suites |
| Acceptance / UAT | Confirm user and business expectations | Product owner and representative users complete tasks |

## 3.2 Test Pyramid

```mermaid
flowchart BT
    U["Unit tests<br/>Many · fast · isolated"]
    I["Integration and contract tests<br/>Focused · dependency-aware"]
    E["System and end-to-end tests<br/>Fewer · complete journeys"]
    U --> I --> E
```

The test suite was structured around many fast, focused tests, fewer integration tests and a smaller number of end-to-end tests. E2E tests were retained for complete user journeys rather than used to verify every small condition. This was treated as a design principle, not a fixed numerical ratio.

## 3.3 Coverage Dimensions

Coverage was reviewed across more than code lines:
- **Requirement coverage:** approved requirements with linked tests.
- **Workflow coverage:** critical user journeys tested end to end.
- **Risk coverage:** high-risk scenarios with verification.
- **Branch and condition coverage:** important decision paths exercised.
- **API coverage:** endpoints, methods, status codes, validation and authorisation.
- **Data coverage:** constraints, migrations, transactions and recovery.
- **Browser/device coverage:** supported combinations tested.
- **Accessibility coverage:** applicable WCAG checks and manual assistive-technology review.
- **Security coverage:** threat scenarios and control verification.
- **AI evaluation coverage:** only for approved AI use cases.

Code coverage is diagnostic. High line coverage does not prove correct assertions, complete requirement coverage or good product quality.

## 3.4 Coverage Reporting

The quality reporting model captured:
- Total critical and high-priority requirements.
- Requirements with at least one passing test.
- Critical workflows with passing E2E evidence.
- Testing covered cases passed, failed, blocked and not executed.
- Open defects by severity.
- Known exclusions and accepted risks.

Aggregate pass percentages were not reported without without showing critical failures and blocked tests separately.

---

# 4. Test Environment & Data Management

## 4.1 Environment Separation

| Environment | Purpose | Data policy |
|---|---|---|
| Local | Developer feedback and unit tests | Synthetic local fixtures |
| CI | Repeatable automated checks | Ephemeral synthetic data |
| Test / QA | Integration, system and regression | Controlled synthetic or sanitised data |
| Staging | Release-candidate verification and UAT | Production-like configuration; no unapproved live personal data |
| Production | Real users and live operations | Real operational data under production controls |

Environment configuration was explicitly defined. Test configurations were isolated to prevent accidental connections to production databases, real payment services or external accounts.

## 4.2 Test Data Principles

- Prefer synthetic data that resembles realistic usage without identifying real people.
- Do not copy production personal data into lower environments without documented, approved sanitisation.
- Keep fixtures version-controlled where safe and useful.
- Make setup repeatable and teardown reliable.
- Include valid, invalid, boundary, expired, duplicated and adversarial records.
- The team used separate credentials and service accounts per environment.
- Ensure test data cannot trigger real email, payment or external side effects.

## 4.3 Thinksy Test Data Categories

| Category | Examples |
|---|---|
| Identity | Guest, verified user, expired session, revoked session |
| Match | New, active, completed, abandoned, expired |
| Round | Not started, active, locked, completed, invalid transition |
| Challenge | Published version, draft, retired version, malformed definition |
| Experiment | Valid input, invalid input, duplicate request, limit reached |
| Prediction | Valid, invalid format, late, repeated submission |
| Ownership | Owner, unrelated user, missing owner, stale session |
| Persistence | Existing record, missing relation, constraint violation |
| Failure | Timeout, unavailable dependency, malformed response, interrupted connection |

## 4.4 Environment Readiness

- Correct application build and commit are identified.
- Database schema version is recorded.
- Migrations have been applied and verified.
- Environment variables and secrets are injected securely.
- External services use test endpoints or safe mocks.
- Logging and error reporting are available.
- Testing covered fixtures are loaded.
- Time, locale and timezone assumptions are controlled.
- Network and browser configuration are recorded.
- Destructive tests cannot affect shared or production data.

---

# 5. Unit Testing & Domain Logic Verification

## 5.1 Unit Test Scope

The unit-test scope prioritised:
- Input validation and normalisation.
- Challenge definition parsing and validation.
- Deterministic rule evaluation.
- Experiment limits and eligibility.
- Prediction validation.
- Scoring and result calculation.
- Match and round state transitions.
- Idempotency-key handling logic.
- Permission decisions.
- Time and expiry calculations.
- Error mapping and response construction.

## 5.2 Deterministic Engine Tests

The game engine was treated as a critical trust boundary. Its deterministic contract requires a fixed challenge version and valid input to return the same result.

Verification covered:
- Same challenge version + same input → same output.
- Different valid inputs → outputs match the defined rule.
- Invalid input → controlled validation failure.
- Boundary values → documented behaviour.
- Hidden rule and private metadata are not returned in public output.
- Challenge version changes do not alter an existing match pinned to an earlier version.
- Engine execution has no dependency on client-provided answers or hidden state.

**Example test contract**

```text
Given:
  challenge_version = CV-001
  input = {"value": 7}

When:
  the authoritative engine evaluates the input

Then:
  the returned output equals the expected fixture output
  the result is reproducible across repeated executions
  private challenge metadata is not included in the public result
```

Expected outputs were defined through independently reviewed challenge fixtures, not by calling the same implementation under test to generate expected values.

## 5.3 Property-Based and Invariant Testing

Where practical, test general properties across generated inputs:
- The engine never returns output outside the challenge's declared schema.
- A completed round cannot transition back to active.
- An experiment count never exceeds its configured limit.
- A match cannot be mutated by a non-owner.
- A duplicate idempotent request does not increase the experiment count.
- A pinned challenge version remains unchanged for the match lifetime.
- A failed transaction does not leave partial domain state.

Property-based test generation was configured to retain seeds or failing cases so discovered failures could be reproduced.

## 5.4 Unit Test Exit Criteria

- Critical domain functions have explicit expected-result assertions.
- Boundary and invalid cases are included.
- Tests do not depend on execution order.
- Tests are repeatable.
- Failures identify relevant input and invariant.
- No test passes solely because it does not throw an exception.

---

# 6. Integration, Contract & API Testing

## 6.1 Integration Testing

Verify behaviour across actual application boundaries:
- HTTP route → session middleware → authorisation → domain service.
- Domain service → PostgreSQL repository.
- Match service → challenge version resolver → deterministic engine.
- Experiment submission → persistence → response construction.
- Prediction submission → state transition → result persistence.
- Analytics event creation → durable event handling, where implemented.

Database integration tests used a real test database for database integration tests where possible. Mocks are appropriate for unavailable or expensive external dependencies, but they do not replace verification of actual database and transaction behaviour.

## 6.2 API Test Matrix

| Dimension | Verification |
|---|---|
| Method and route | Supported method works; unsupported method is rejected |
| Authentication | Required identity/session is enforced |
| Authorisation | Ownership and role restrictions are enforced |
| Input schema | Missing, malformed, oversized and unexpected fields are handled |
| Business rules | Valid and invalid state transitions are enforced |
| Response | Status, schema and public fields match contract |
| Persistence | Expected records and state changes are committed |
| Idempotency | Retry behaviour matches endpoint contract |
| Concurrency | Simultaneous requests do not corrupt state |
| Failure handling | Dependency and internal failures return safe errors |
| Information exposure | Private rules, tokens and internal details are not leaked |

## 6.3 API Security and Negative Cases

For each protected resource endpoint, test:
- A user can access their own permitted resource.
- A different user cannot read the resource.
- A different user cannot mutate the resource.
- An unauthenticated request receives the defined response.
- An expired or revoked session is rejected.
- Altering a resource identifier cannot bypass ownership checks.
- Extra client-supplied fields cannot override server-controlled values.
- Repeated or replayed requests follow the idempotency contract.

## 6.4 Contract Testing

The API contract was defined to cover request method and route, required and optional fields, types and constraints, authentication, authorisation, success and error schemas, status codes, idempotency semantics, versioning and compatibility expectations.

Frontend and backend changes were governed by the same approved contract. A successful HTTP response was not treated as sufficient when its shape or semantics were incorrect.

---

# 7. System, End-to-End & Workflow Testing

## 7.1 Critical User Journeys

The following journeys were included in the end-to-end coverage model:

1. A new visitor opens Thinksy and understands the primary action.
2. A guest starts a match.
3. The server creates the match and pins a valid challenge version.
4. The player submits an experiment.
5. The player receives the observable output.
6. The player reviews accumulated evidence.
7. The player submits a prediction.
8. The system evaluates the prediction and completes the round.
9. The player sees the result and next available action.
10. The player can leave and return according to supported session behaviour.

Additional journeys, where implemented:
- Sign-in or account linking.
- Profile and progression updates.
- Match history.
- Social features.
- Virtual economy or purchase flow.
- Account deletion and privacy requests.

Do not make an unimplemented feature a release requirement.

## 7.2 Workflow State Coverage

Workflow coverage included normal and invalid progression, repeated submission, browser refresh, navigation away and return, network interruption, session expiry, concurrent requests, server restart and dependency failure.

## 7.3 Browser Automation

Browser test coverage focused on user-visible behaviour:
- Page loads and primary controls are available.
- Form validation is understandable.
- Loading, success, empty and error states are visible.
- Keyboard interactions work.
- Navigation and focus behaviour are sensible.
- Critical actions cannot accidentally be submitted twice.
- UI reflects authoritative server state after refresh.
- A failed request does not display a false success state.

Avoid fragile selectors, arbitrary fixed sleeps and implementation-specific CSS dependencies. Prefer stable accessible names and test identifiers.

## 7.4 E2E Exit Criteria

- Every critical journey has at least one passing test.
- High-risk failure and recovery paths are represented.
- Results identify browser, build and environment.
- Flaky tests are quarantined only through a documented process with an owner and resolution target.
- No critical journey is accepted solely on a developer's manual demonstration.

---

# 8. Database, Persistence & Migration Testing

## 8.1 Database Correctness

Verify primary keys, foreign keys, unique constraints, required fields, check constraints, indexes, transaction boundaries, isolation assumptions, referential integrity, ownership boundaries, timestamp and expiry semantics, and durable state after process restart.

## 8.2 Transaction Testing

For multi-step operations, test success and failure paths:
- Creating a match and associating its pinned challenge version.
- Recording an experiment and updating relevant counters.
- Accepting a prediction and completing a round.
- Recording a purchase and updating a virtual balance, if implemented.

The transaction integrity standard prevents failed operations from leaving partially committed state. Rollback verification was defined to include database inspection after failure, not merely an API response check.

## 8.3 Migration Testing

Every schema migration was assigned the following verification checks:
- Apply it to an empty database.
- Apply it to a representative prior schema.
- Verification covered resulting schema and constraints.
- Validate required backfills.
- Testing covered rollback or documented forward-recovery.
- Confirm application compatibility with the migrated schema.
- Confirm migration failure does not leave unsafe partial state.
- Record migration version and execution evidence.

A migration succeeding on an empty developer database is not sufficient evidence.

## 8.4 Data Integrity and Recovery

Persistence and recovery test scenarios covered duplicate writes, missing related records, constraint violations, interrupted transactions, connection loss during writes, database restart and controlled backup restoration. Select and document recovery-point and recovery-time objectives before treating them as acceptance criteria.

A configured backup schedule alone is not proof of recoverability. Restore evidence is required.

---

# 9. Regression Testing & Change Impact

## 9.1 Regression Suite

The regression suite protected:
- Guest session creation and continuity.
- Match creation and challenge version pinning.
- Deterministic engine outputs.
- Experiment validation and limits.
- Prediction submission and scoring.
- State transition rules.
- Ownership and authorisation.
- API response contracts.
- Database constraints and migrations.
- Error and retry behaviour.
- Critical browser workflows.

## 9.2 Change Impact Analysis

Change-impact review identified affected requirements, modules, APIs, database tables and migrations, user journeys, security controls, test suites and documentation.

A change to the deterministic engine triggers engine fixture, property/invariant, integration and relevant E2E regression tests. A change to session middleware triggers authentication, expiry, ownership and critical workflow tests.

## 9.3 Regression Policy

- Relevant automated regression checks run in CI.
- Critical regressions block merge or release.
- A skipped test requires a reason, owner and follow-up.
- A flaky test is not silently treated as a pass.
- Testing covered changes receive code review.
- New defects produce regression tests where practical.

---

# 10. Usability & User Acceptance Testing

## 10.1 Usability Objectives

Because Thinksy asks users to reason about an unfamiliar system, the usability standard was defined to make investigation understandable without revealing the hidden rule.

Evaluate whether users can:
- Understand what the game asks them to do.
- Start a match without unnecessary friction.
- Form and submit experiments.
- Interpret returned outputs.
- Compare evidence across attempts.
- Understand remaining limits and current state.
- Commit a prediction with confidence about what the action means.
- Understand the result and next available action.
- Recover from an error without losing trust.

## 10.2 Moderated Usability Sessions

Use representative participants and realistic tasks. Avoid teaching participants how to complete the task before observing their behaviour.

Capture task completion, time on task, misclicks, repeated actions, confusion, requests for help, abandonment, user confidence and qualitative comments.

A small qualitative sample is useful for identifying friction and generating hypotheses. Do not present it as statistically representative of all users.

## 10.3 User Acceptance Testing

UAT validates whether the product meets agreed user and business expectations. Define participant roles, scenarios, preconditions, test accounts, expected outcomes, pass/fail criteria, feedback collection, defect severity rules and sign-off authority.

UAT is not a substitute for security, automated regression or technical verification.

## 10.4 UAT Sign-Off

UAT may be accepted when mandatory scenarios have been executed, critical/high acceptance criteria pass, no unresolved blocker or critical usability defect remains, residual issues are documented and accepted, and evidence and sign-off authority are recorded.

---

# 11. Accessibility Testing

## 11.1 Accessibility Standard

WCAG 2.2 Level AA was adopted as the target as the target for applicable web experiences, subject to product and legal review. This is a target to verify, not a claim of compliance.

## 11.2 Accessibility Test Areas

| Area | Verification |
|---|---|
| Keyboard | All interactive functionality works without a mouse |
| Focus | Visible focus indicator and logical focus order |
| Semantics | Correct headings, landmarks, labels and control semantics |
| Screen readers | Meaningful names, roles, states and announcements |
| Contrast | Text and relevant UI components meet applicable criteria |
| Forms | Inputs have labels; errors are associated and understandable |
| Dynamic updates | Important state changes are announced appropriately |
| Motion | Reduced-motion preference is respected where applicable |
| Zoom and reflow | Content remains usable at supported zoom and viewport sizes |
| Colour | Meaning is not conveyed by colour alone |
| Touch | Controls have usable target sizes and spacing |

## 11.3 Automated and Manual Review

Automated scanners detect some issues but cannot establish full accessibility. Combine automated scans with keyboard-only review, screen-reader review, zoom/reflow checks and manual review of focus, labels, instructions and error recovery.

## 11.4 Accessibility Exit Criteria

No known critical accessibility blocker remains in a critical journey. Automated findings are reviewed, manual checks are recorded and accepted exceptions have an owner, rationale and remediation plan.

---

# 12. Browser, Device & Compatibility Testing

## 12.1 Supported Matrix

A supported browser and device matrix was defined based on product analytics, target users and support policy. Consider current and previous supported major versions of primary desktop browsers, common mobile browsers on supported iOS and Android versions, desktop and mobile viewports, touch, mouse and keyboard input, and standard and high-density displays.

Support was not claimed for a browser or device that has not been tested.

## 12.2 Compatibility Checks

Verify layout and responsive behaviour, font rendering, input controls, navigation and history, storage and cookies, session continuity, refresh and back/forward navigation, network interruption, keyboard and touch interactions, browser console errors and performance on representative devices.

## 12.3 Responsive Layout Validation

Test actual interfaces at representative narrow, medium and wide viewports. Check horizontal overflow, hidden controls, unreadable text, overlapping content, incorrect focus order, inaccessible dialogs and unusable experiment or prediction controls.

---

# 13. Performance, Latency & Scalability Testing

## 13.1 Performance Questions

Performance testing was structured to establish:
- How quickly does the application become usable?
- How quickly do critical API operations complete?
- How does response time change as concurrency increases?
- What happens when the database or another dependency slows down?
- Does the system remain correct under load?
- What are resource and infrastructure costs at representative usage?

## 13.2 Performance Test Types

| Test | Purpose |
|---|---|
| Baseline | Establish behaviour at low/normal load |
| Load | Evaluate expected workload |
| Stress | Identify where performance or correctness degrades |
| Spike | Evaluate sudden traffic increases |
| Soak | Identify degradation over an extended period |
| Concurrency | Validate simultaneous operations and state integrity |
| Database | Examine query latency, locks, indexes and connection pools |
| Frontend | Measure loading, rendering and interaction responsiveness |

## 13.3 Metrics

The performance report captured throughput, p50/p95/p99 latency, error and timeout rates, CPU and memory, database query latency, connection pool saturation, lock waits, browser loading and interaction metrics, queue depth if queues exist, and resource cost per representative workload.

Report the workload profile alongside results: request mix, concurrency, duration, environment, dataset size and software version.

## 13.4 Performance Acceptance

Phase 4 and Phase 5 may define target thresholds. Check the current approved architecture and record those thresholds in the test plan before execution.

Do not invent or retroactively adjust thresholds to make a test pass. If a target is missed, record the gap, impact, owner and decision.

## 13.5 Load Test Safety

Load testing was restricted to an isolated test environment, explicit request and concurrency limits, synthetic accounts and data, monitoring during execution and stop conditions for unsafe resource or error levels. Load tests were not sent to production unless separately authorised.

---

# 14. Reliability, Resilience & Failure Handling

## 14.1 Failure Scenarios

Test API timeouts, client disconnects during submission, server restart, database interruption, transaction rollback, invalid or stale sessions, dependency unavailability, malformed external responses, rate limits, duplicate requests, browser refresh during an operation and incompatible application/schema versions.

## 14.2 Recovery Requirements

The system's defined recovery behaviour returns controlled errors, avoid exposing stack traces or secrets, preserve committed state, roll back incomplete transactions, support safe retry where idempotent, avoid duplicate experiment or prediction records, reconcile UI state with server state, log sufficient diagnostic context without sensitive data and communicate when an action has not completed.

## 14.3 Failure-State UX

Every critical action was specified with a pending state, a success state shown only after authoritative confirmation, a useful failure state, a safe retry or recovery path, protection against accidental duplicate submission and a clear indication when an unknown outcome required reconciliation.

The failure-handling standard recognises that a client timeout does not prove that the server failed to commit. Non-idempotent operations are not blindly resubmitted by the UI.

## 14.4 Resilience Sequence

```mermaid
sequenceDiagram
    participant U as Player
    participant F as Frontend
    participant A as API
    participant D as Database
    U->>F: Submit experiment
    F->>A: Request + idempotency key
    A->>D: Validate and persist
    alt Commit succeeds
        D-->>A: Committed result
        A-->>F: Authoritative response
        F-->>U: Show output
    else Database or service failure
        D-->>A: Failure
        A-->>F: Safe error response
        F-->>U: Explain failure and recovery
    else Client connection lost after commit
        A-->>D: Commit completed
        Note over F,A: Client did not receive response
        U->>F: Retry or refresh
        F->>A: Retry with same idempotency key
        A-->>F: Return original operation result
        F-->>U: Reconcile authoritative state
    end
```

---

# 15. Security, Privacy & Vulnerability Testing

## 15.1 Security Verification Scope

Verify authentication and session lifecycle, authorisation and ownership, broken object-level authorisation (BOLA), input validation and output encoding, SQL injection, cross-site scripting (XSS), cross-site request forgery (CSRF) where applicable, rate limiting, session fixation and token exposure, cookie flags and transport security, security headers, secret exposure, dependency vulnerabilities, insecure direct object references and information disclosure through errors and logs.

## 15.2 Thinksy-Specific Threat Scenarios

- A player attempts to retrieve another player's match.
- A player changes a match or challenge identifier to access private state.
- A client submits a forged score or result.
- A client attempts to alter the challenge version.
- A client requests hidden challenge rules or private metadata.
- A player replays an experiment or prediction request.
- A user attempts to exceed experiment limits through concurrent requests.
- A guest session is reused after expiry or revocation.
- Malformed challenge or input data attempts to trigger unsafe execution.
- User-controlled content attempts to inject executable content into the interface.

## 15.3 Hidden-Rule Protection

The hidden-rule protection requirement keeps private rules server-side. The verification scope includes API responses, browser network payloads, frontend bundles and static assets, error responses, client-visible logs, analytics events, cached responses and debug/development endpoints.

The client receives only the information required to display public state and observable output.

## 15.4 Prompt Injection Testing — Conditional

Prompt injection testing applies only if an approved AI capability accepts untrusted natural-language content or uses tools, retrieval or external context.

If applicable, test user content attempting to override system instructions, hostile instructions in retrieved documents, tool output containing instructions, attempts to reveal system prompts or secrets, unauthorised tool invocation, cross-user access, malicious challenge drafts or uploaded material and indirect prompt injection.

The AI security model treats the model as outside the authorisation boundary; tool permissions and data access remain enforced by deterministic application code.

## 15.5 Privacy Testing

Privacy verification covered data minimisation, access restrictions, safe logging, protected session identifiers and credentials, retention and deletion rules where applicable, export and deletion flows, analytics minimisation and exclusion of unapproved production personal data from test environments.

## 15.6 Vulnerability Management

Every finding records ID, affected component/version, severity and exploitability, evidence and reproduction steps, potential impact, remediation owner, fix version, retest result and exception approval if unresolved.

A clean automated scan does not establish application security. Manual threat-based testing remains necessary.

---

# 16. AI Evaluation Framework — Conditional Capability Track

## 16.1 AI Is Not an Assumed Gameplay Dependency

Thinksy's authoritative game loop is deterministic. AI model accuracy, prompt reliability, RAG quality, agent behaviour and inference cost are not core release gates unless an AI feature is explicitly approved and included in the shipped product.

The current baseline does not require AI-generated gameplay outcomes, LLM-based scoring, RAG/vector search, fine-tuned models, autonomous agents, agent orchestration or multimodal inference.

If a future approved capability introduces any of these, it requires a separate evaluation plan, risk review and release gate.

## 16.2 AI Capability Evaluation Record

| Field | Required definition |
|---|---|
| Capability ID | Stable identifier |
| User problem | Why AI is needed |
| Intended users | Who can access it |
| Inputs | Data sent to model or retrieval system |
| Outputs | Expected output format and purpose |
| Prohibited behaviour | What the system must not do |
| Model and version | Exact provider/model identifier where available |
| Prompt version | System and task prompt version |
| Tools | Permitted tools and scopes |
| Retrieval sources | Approved corpus and access rules, if applicable |
| Evaluation dataset | Versioned examples and expected outcomes |
| Quality metrics | Measurable success criteria |
| Safety tests | Adversarial and misuse scenarios |
| Cost and latency limits | Approved operating bounds |
| Human oversight | Review and escalation requirements |
| Rollback | How the capability is disabled or reverted |

## 16.3 AI Evaluation Dimensions

| Dimension | Evaluation question |
|---|---|
| Accuracy | Is the output correct for the task? |
| Relevance | Does it address the user's actual request? |
| Groundedness | Are factual claims supported by permitted sources? |
| Hallucination | Does it invent facts, sources or evidence? |
| Consistency | Does equivalent input produce acceptably consistent output? |
| Instruction following | Does it follow approved system and task constraints? |
| Output quality | Is the result complete, clear and usable? |
| Structured output | Does it conform to the required schema? |
| Safety | Does it refuse or safely handle prohibited requests? |
| Robustness | Does it handle malformed, ambiguous and adversarial inputs? |
| Latency | Does it meet the approved response-time target? |
| Cost | Does it remain within approved cost per task or user? |
| Reliability | Does it handle timeouts, provider errors and rate limits safely? |

The evaluation reporting standard prevents a single overall score from concealing a critical failure in safety, privacy, groundedness or tool permissions.

## 16.4 Evaluation Dataset Design

Create a versioned dataset containing representative normal cases, common variations, boundary cases, ambiguous requests, missing-context cases, malformed inputs, adversarial cases, sensitive or prohibited requests, cases where the correct behaviour is to abstain and regression cases derived from previous failures.

Each record includes case ID, input, relevant context/source set, expected properties or reference answer, required constraints, risk category, evaluation method and dataset version.

Maintain a stable regression set and a separate development set to reduce overfitting to known examples.

## 16.5 Model Benchmarking

Model benchmarking was scoped to candidate models relevant to the approved use case. Record provider/model identifier, model version, prompt version, dataset version, generation parameters, tool and retrieval configuration, number of cases, quality metrics, latency distribution, token/usage volume, cost assumptions, failure categories, date and environment.

Do not compare results if prompts, datasets, permissions or evaluation conditions differ without documenting the differences.

## 16.6 Human Evaluation

Human review is required when output quality cannot reliably be judged by deterministic checks alone. Human evaluation used a rubric for correctness, relevance, completeness, clarity, groundedness, instruction compliance, safety and actionability.

Where practical, use multiple reviewers for high-impact outputs, hide model identity during comparative review, record disagreements, resolve rubric ambiguity and preserve failure examples. Human evaluation does not replace schema, security or permission checks.

## 16.7 Hallucination & Groundedness Evaluation

For source-grounded tasks, the evaluation framework covered:
- Verification covered each material factual claim against approved source material.
- Identify unsupported claims.
- Check whether citations refer to the correct source.
- Check whether cited sources support the associated statement.
- Testing covered missing-source and conflicting-source cases.
- Confirm uncertainty is communicated or the system abstains when evidence is insufficient.

A citation being present does not prove that an answer is grounded.

## 16.8 RAG Evaluation — Only If Retrieval Is Approved

For any approved retrieval-augmented generation capability, retrieval and generation were evaluated as separate quality dimensions.

**Retrieval quality:** Recall@k, Precision@k, MRR where ranking is relevant, nDCG where graded relevance labels exist, permission filtering and source freshness/version correctness.

**Generation quality:** groundedness, answer relevance, completeness, citation correctness, unsupported-claim rate and appropriate abstention.

Test relevant source present/absent, similar sources, conflicting sources, outdated sources, restricted sources and malicious instructions embedded in sources.

A vector database or RAG pipeline was not introduced or RAG pipeline solely to satisfy this test plan. Evaluation follows an approved product requirement.

## 16.9 Agent & Tool Evaluation — Only If Agents Are Approved

For any approved AI agent or tool-calling workflow, evaluation covered correct tool selection, arguments and schema, permission enforcement, tool-result interpretation, task completion, unnecessary calls, repeated or looping calls, timeout and failure handling, partial-completion recovery, side-effect control, confirmation before consequential actions and auditability.

The application enforces tool permissions outside the model. A model's claim that it completed an action is not evidence that the action occurred.

## 16.10 Prompt Reliability & Versioning

For every approved prompt, store a stable identifier and version, record model and generation configuration, define required and prohibited behaviour, validate structured output against a schema, test normal/boundary/adversarial inputs, run regression evaluation after changes, compare against the approved baseline and retain rollback capability.

Prompt changes are product changes. They require review and evaluation, not informal production editing.

## 16.11 AI Evaluation Pipeline

```mermaid
flowchart TD
    A["Approved AI use case"] --> B["Define behaviour and risk"]
    B --> C["Create versioned evaluation dataset"]
    C --> D["Pin model, prompt and tool configuration"]
    D --> E["Run automated evaluation"]
    E --> F["Run adversarial and safety tests"]
    F --> G["Human review where required"]
    G --> H["Analyse quality, latency and cost"]
    H --> I{"Approved thresholds met?"}
    I -- "No" --> J["Diagnose failure and revise"]
    J --> D
    I -- "Yes" --> K["Record evaluation evidence"]
    K --> L["Controlled release decision"]
```

## 16.12 AI Release Gate

An AI capability cannot pass release review unless its use case and scope are approved; model, prompt, dataset and configuration are versioned; metrics and thresholds are defined before execution; critical safety and privacy tests pass; tool permissions are enforced outside the model; groundedness and citation behaviour pass where applicable; latency and cost are within limits; failure/fallback is tested; human oversight is defined for consequential outputs; and rollback or disablement is available.

If no AI capability is approved, mark this track **Not Applicable** for that release. Model benchmarks were not fabricated or AI quality scores.

---

# 17. AI Security, Bias & Adversarial Evaluation — Conditional Scope

## 17.1 Adversarial Test Categories

The adversarial test catalogue for an approved AI capability included instruction override attempts, direct and indirect prompt injection, data extraction and secret disclosure attempts, cross-user data access, unsafe tool invocation, malformed structured output, context flooding, ambiguous/conflicting instructions, repeated tool calls and agent loops, refusal failures, jailbreak-style inputs and retrieval poisoning where retrieval exists.

## 17.2 Bias Assessment

Bias assessment was defined in relation to the actual use case and the decisions or outputs it influences.

The bias review examined whether output quality differed across relevant groups, whether evaluation data is unrepresentative, whether unsupported demographic assumptions occur, whether language or accessibility differences create unequal outcomes and whether human reviewers can identify and correct problematic outputs.

Do not claim a model is unbiased based on a small test set. Record population, dataset limitations, observed differences and residual risks.

## 17.3 AI Privacy Controls

Verify that only approved data is sent to the provider, personal/sensitive data is minimised, provider retention and training terms are reviewed, secrets are excluded from prompts, retrieval is permission-filtered, user data cannot leak across accounts, evaluation data is protected and deletion/retention requirements are respected.

## 17.4 AI Failure and Fallback

AI failure testing covered provider unavailability, rate limits, timeout, invalid model response, schema failure, empty response, refusal/abstention, retrieval failure, tool failure and partial task completion.

The AI failure-handling standard prevents failed or unverified AI actions from being presented as completed. Optional capabilities fail safely and preserve the deterministic product experience.

---

# 18. Defect Management & Triage

## 18.1 Defect Record

The defect record captured:
- Defect ID and summary.
- Environment and build.
- Affected feature and requirement.
- Severity and priority.
- Reproduction steps.
- Expected and actual result.
- Evidence: screenshot, logs, trace or test output.
- Reproducibility.
- Impacted users or data.
- Assigned owner.
- Root cause, when known.
- Fix version and retest result.
- Closure status.

## 18.2 Severity Classification

| Severity | Meaning | Release treatment |
|---|---|---|
| Critical / S0 | Security compromise, data loss/corruption, unauthorised access or core system unusable | Release blocker |
| High / S1 | Critical workflow broken, major integrity failure or severe user impact | Blocker unless formally exceptional and authorised |
| Medium / S2 | Important functionality impaired with viable workaround | Review against scope and risk |
| Low / S3 | Minor issue with limited impact | May be scheduled after release with owner |

Severity describes impact. Priority describes urgency. They are not interchangeable.

## 18.3 Defect Lifecycle

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Triaged
    Triaged --> Assigned
    Assigned --> InProgress
    InProgress --> ReadyForRetest
    ReadyForRetest --> Verified
    ReadyForRetest --> Reopened: Failed retest
    Reopened --> InProgress
    Verified --> Closed
    Triaged --> Deferred: Approved deferral
    Deferred --> Triaged: Reassessed
    Closed --> [*]
```

## 18.4 Triage Rules

Critical security, privacy, data integrity and gameplay correctness defects receive immediate review. A defect without reproducible evidence may remain under investigation, but it is retained in the defect process rather than silently discarded. Deferrals require an owner, rationale, impact assessment and review date. Reopened defects link to failed retests. Fixes include regression coverage where practical. Known issues are visible in release records as appropriate.

---

# 19. Test Automation, CI Quality Gates & Reporting

## 19.1 Automated Quality Pipeline

```mermaid
flowchart TD
    A["Pull request"] --> B["Format, lint and type checks"]
    B --> C["Dependency and secret checks"]
    C --> D["Unit tests"]
    D --> E["Build"]
    E --> F["Integration and contract tests"]
    F --> G["Database migration checks"]
    G --> H["Browser and E2E smoke tests"]
    H --> I["Security and accessibility checks"]
    I --> J{"Required checks pass?"}
    J -- "No" --> K["Block merge / investigate"]
    J -- "Yes" --> L["Review and merge"]
    L --> M["Release candidate regression"]
    M --> N["Staging, UAT and release review"]
```

The exact pipeline order may change based on execution time and dependencies. Required gates remain explicit.

## 19.2 Pull Request Quality Gate

The pull-request merge gate was defined to require formatting, lint and type checks pass; relevant unit, integration and contract tests pass; build succeeds; blocking security/dependency findings are resolved; migrations are reviewed and validated; new or changed behaviour is tested; code review is complete; and required documentation is updated.

## 19.3 Release Candidate Quality Gate

A release candidate requires relevant full regression, critical E2E journeys, migration and integrity checks, change-appropriate security review, accessibility and compatibility review, performance evidence for material changes or planned scale increases, UAT sign-off, defect and risk review, rollback/recovery plan and release-owner approval.

## 19.4 Test Reporting

| Measure | What to report |
|---|---|
| Execution | Passed, failed, blocked, skipped, not run |
| Requirement coverage | Critical/high requirements with passing evidence |
| Workflow coverage | Critical journeys passing |
| Defects | Open defects by severity and age |
| Regression | Failures and changed baseline |
| Security | Findings, severity, remediation and exceptions |
| Accessibility | Automated findings and manual outcomes |
| Compatibility | Tested browser/device matrix |
| Performance | Workload, latency percentiles, throughput and errors |
| AI evaluation | If applicable: dataset, metrics, failures, cost and latency |
| UAT | Scenarios, feedback and sign-off |
| Release decision | Go, no-go or conditional approval with authority |

Test count and code coverage are useful signals, not proof of release readiness.

---

# 20. Release Validation & Go/No-Go Decision

## 20.1 Release Validation Checklist

**Functional and workflow**
- Critical requirements have passing evidence.
- Critical user journeys pass.
- Deterministic engine fixtures and invariants pass.
- Match, round, experiment and prediction transitions are correct.
- Public responses do not expose private challenge data.

**Data and backend**
- Database migrations are validated.
- Transactions and constraints behave correctly.
- Ownership and authorisation checks pass.
- Retry and idempotency behaviour is verified.
- Backup/restore evidence exists according to operational policy.

**Experience**
- Loading, empty, error and success states are reviewed.
- Critical workflows pass usability review.
- Keyboard and accessibility checks are complete.
- Supported browser/device combinations are verified.

**Security and privacy**
- No unresolved critical security or privacy finding remains.
- Session and access controls pass.
- Sensitive data is not exposed in responses or logs.
- Relevant abuse and rate-limit controls are verified.

**Reliability and performance**
- Failure and recovery scenarios pass.
- Performance targets are evaluated against the approved workload.
- No unresolved critical data-integrity or reliability defect remains.

**AI, where applicable**
- Approved AI use case has a versioned evaluation record.
- Quality, groundedness, safety and privacy thresholds pass.
- Tool permissions and failure handling are verified.
- Cost and latency are within approved limits.
- Rollback or disablement is available.

**Operational readiness**
- Release version and commit are recorded.
- Monitoring and error reporting are available.
- Known issues and accepted risks are documented.
- Rollback procedure is understood and tested where required.
- Release owner and approver are identified.

## 20.2 Go / No-Go Rules

**GO** only when mandatory acceptance criteria pass and no unresolved release-blocking defect remains.

**NO-GO** when a critical workflow is broken, deterministic outcomes are incorrect, private challenge or another user's data can be exposed, authorisation/session controls fail materially, data integrity is at risk, a critical security/privacy issue remains, a required migration or rollback path is unsafe, or required evidence is missing.

**CONDITIONAL GO** may be considered only for non-blocking known issues. It requires written risk/impact assessment, explicit acceptance by the authorised release owner, mitigation/workaround, named remediation owner and target, and communication where appropriate.

A conditional approval cannot waive a critical security, privacy or data-integrity failure.

## 20.3 Release Decision Record

Record release identifier and commit, environment, test execution window, suite and dataset versions, results and evidence links, open defects, accepted risks and exceptions, UAT sign-off, security/privacy status, performance/reliability evidence, AI evaluation status (Pass / Fail / Not Applicable), go/no-go decision, decision owner and timestamp.

---

# 21. Monitoring, Production Validation & Continuous Quality

## 21.1 Post-Release Validation

A successful staging test does not guarantee production health. After deployment, validate application health/readiness, critical API availability, database connectivity, session creation and continuity, match creation and completion, experiment and prediction submission, error rates and latency, unexpected state transitions, database resource behaviour and client-side errors on critical journeys.

Use controlled smoke tests that cannot corrupt real user data or trigger unapproved external side effects.

## 21.2 Production Quality Signals

Monitor API availability and error rates, latency percentiles, failed/abandoned critical workflows, database errors and slow queries, session/authentication failures, rate-limit events, client-side exceptions, unexpected match/round transitions, support reports and user feedback.

Metrics were assigned defined event semantics and owners. The monitoring standard excludes personal data that is not required for the operational purpose.

## 21.3 Continuous Quality Loop

```mermaid
flowchart LR
    A["Production signals"] --> B["Detect anomaly or feedback"]
    B --> C["Triage and reproduce"]
    C --> D["Identify root cause"]
    D --> E["Fix and add regression test"]
    E --> F["CI and release validation"]
    F --> G["Controlled deployment"]
    G --> A
```

## 21.4 Learning from Defects

For material incidents and recurring defects, document what happened, identify underlying cause rather than only the symptom, determine why existing tests did not detect it, add or improve tests, update monitoring or alerting, update documentation and assign follow-up actions.

The objective is to improve the system, not assign blame.

---

# 22. Test Documentation & Evidence Management

## 22.1 Required Quality Artifacts

The quality documentation set included:
1. Quality strategy and test plan.
2. Requirement traceability matrix.
3. Test case catalogue.
4. Test data and fixture definitions.
5. Automated test suites.
6. Manual test execution records.
7. Defect register.
8. Security and privacy test report.
9. Accessibility review.
10. Compatibility matrix.
11. Performance test report.
12. AI evaluation report, if applicable.
13. UAT report and sign-off.
14. Release validation checklist.
15. Release decision record.
16. Post-release smoke test and monitoring review.

## 22.2 Evidence Standards

Evidence identifies test/requirement ID, application version or commit, environment, execution date/time, test data or dataset version, expected result, actual result, pass/fail/block status, relevant logs/screenshots/traces/query results and tester or automation identity.

Secrets were excluded, access tokens or unnecessary personal data in evidence.

## 22.3 Evidence Retention

Define retention according to operational, legal and privacy requirements. Retain enough evidence to support release decisions, defect investigation, regression analysis, security review and auditability.

---

# 23. Phase 6 Risks & Mitigation

| Risk | Potential impact | Mitigation |
|---|---|---|
| Tests mirror implementation assumptions | Incorrect behaviour appears to pass | Independent fixtures, explicit requirements and reviewed expected results |
| Over-reliance on E2E tests | Slow, flaky and difficult-to-debug suite | Balanced test pyramid |
| Missing ownership tests | Cross-user data exposure | Negative BOLA tests for every protected resource |
| Hidden rule leaks through responses | Game integrity compromised | Inspect API, assets, logs, caches and error paths |
| Weak test data | Important edge cases remain undiscovered | Representative synthetic fixtures |
| Non-repeatable tests | Unreliable CI and false failures | Control environment, time, data and random seeds |
| Unsafe migrations | Data loss or deployment failure | Test upgrade, rollback/recovery and compatibility |
| Inadequate load testing | Degradation under real traffic | Representative workload and dependency monitoring |
| Accessibility checked only by scanner | Barriers remain undetected | Automated and manual evaluation |
| AI metrics treated as universal | Misleading quality claims | Use-case-specific metrics and thresholds |
| Prompt injection not tested | Untrusted content influences AI | Adversarial tests for approved AI features |
| Model or prompt changes go untested | Silent output regression | Version and evaluate every material change |
| Defects deferred without ownership | Known risks persist | Owner, rationale and review date |
| Release based on incomplete evidence | Uncontrolled production risk | Explicit release gates and decision records |

---

# 24. Phase 6 Implementation Plan & Execution Sequence

Phase 6 was integrated into the engineering lifecycle rather than treated as a single testing event at the end.

## 24.1 Execution Sequence

| Workstream | Key activities | Completion evidence |
|---|---|---|
| 1. Quality foundation | Define strategy, ownership, environments and gates | Approved test plan |
| 2. Traceability | Map requirements, risks and acceptance criteria | Traceability matrix |
| 3. Test infrastructure | Configure test DB, fixtures and automation | Repeatable test execution |
| 4. Unit/domain verification | Test engine, state transitions, validation and permissions | Unit/property test results |
| 5. Integration/API | Test service boundaries, contracts and persistence | Integration/contract reports |
| 6. System/E2E | Verify critical journeys and failure paths | E2E evidence |
| 7. UX/compatibility | Usability, accessibility and browser/device checks | Review reports |
| 8. Security/privacy | Threat-based tests and vulnerability review | Security/privacy findings |
| 9. Performance/resilience | Baseline, load and failure tests | Performance/resilience reports |
| 10. AI evaluation | Only for approved AI capability | Versioned report or N/A |
| 11. UAT/release | Acceptance, triage and go/no-go | Signed release decision |
| 12. Post-release | Smoke checks and monitoring | Production validation record |

## 24.2 Execution Dependencies

```mermaid
flowchart TD
    A["Requirements and architecture baseline"] --> B["Test strategy and traceability"]
    B --> C["Test environments and fixtures"]
    C --> D["Unit and domain tests"]
    D --> E["Integration and API tests"]
    E --> F["System and E2E tests"]
    F --> G["Security, UX, compatibility and performance"]
    G --> H["UAT"]
    H --> I["Release validation"]
    I --> J["Go / No-Go"]
    J --> K["Post-release validation"]
    AI["Approved AI capability"] -. "Conditional workstream" .-> AIE["AI evaluation and adversarial testing"]
    AIE -. "Applicable release gate" .-> I
```

## 24.3 Phase 6 Completion Conditions

The Phase 6 release-readiness standard was defined around the following completion conditions:
- Quality strategy and acceptance criteria are approved.
- Critical requirements have traceable test evidence.
- Critical workflows pass.
- Deterministic engine correctness and invariants pass.
- API, database and ownership boundaries are verified.
- Regression suite passes for the release candidate.
- Security, privacy, accessibility and compatibility reviews are completed to agreed scope.
- Performance and resilience evidence is recorded against approved targets.
- UAT is completed and signed off.
- AI evaluation is passed for an approved AI capability or marked Not Applicable.
- Critical/high defects are resolved or formally handled under release policy.
- A release decision record exists.
- Post-release validation is prepared.

---

# 25. Phase 6 Final Quality Decision

Phase 6 established the evidence model required to make a responsible release decision.

The standard is not “the application appears to work.” It is:
- Intended behaviour is defined.
- Implementation is tested against that behaviour.
- Critical paths and failure paths are verified.
- Security, privacy and data integrity are tested.
- Experience is evaluated through usability and accessibility checks.
- Performance and reliability are measured under declared conditions.
- Defects are visible and owned.
- AI capabilities, if any, are evaluated independently against use-case-specific criteria.
- Release decisions are traceable to evidence.

**Phase 6 deliverable completed:** Thinksy's testing, evaluation, validation and quality assurance system was established, documented and organised around auditable release-readiness evidence.

**Completion boundary:** Phase 6 completed the quality framework, test catalogue, evaluation criteria, defect process and release decision model. Specific pass/fail outcomes, measured thresholds, vulnerability closure, UAT sign-off and release approval remain tied to dated execution records for the applicable build.

---

# 26. Quality Metrics & Reporting Definitions

Thresholds were required to be approved before execution; they were not to be invented or adjusted after results became known.

## 26.1 Software Quality Metrics

| Metric | Definition | Interpretation |
|---|---|---|
| Test pass rate | Passed tests ÷ executed tests | Report with failures, blocked and skipped counts |
| Requirement coverage | Critical/high requirements with passing linked tests ÷ total critical/high requirements | Measures traceability, not code quality |
| Critical journey pass rate | Passing critical journeys ÷ critical journeys executed | Any critical journey failure requires review |
| Defect escape rate | Defects found after release relative to all defects found in the measurement window | Indicates gaps in pre-release detection |
| Defect reopen rate | Reopened defects ÷ defects sent for verification | May indicate incomplete fixes or weak retesting |
| Mean time to detect | Time between defect introduction and detection | Detection effectiveness signal |
| Mean time to restore | Time from service-impacting incident to restoration | Operational reliability signal |
| Flaky test rate | Tests with inconsistent outcomes under equivalent conditions | Test-suite reliability signal |
| Regression failure count | Regression checks failing on a candidate build | Analyse by severity and scope |

## 26.2 Performance Metrics

Use p50, p95 and p99 latency rather than averages alone. Report workload/concurrency, throughput, latency percentiles, error and timeout rates, resource utilisation, database query/connection behaviour, test duration, environment and build, and cost assumptions where relevant.

## 26.3 AI Metrics — Only When Applicable

| Metric | Meaning | Limitation |
|---|---|---|
| Exact match / task accuracy | Outputs matching defined expected results | Useful only where exact output is meaningful |
| Schema validity | Output conforms to required schema | Valid structure does not imply correct content |
| Groundedness | Claims supported by approved context | Requires a defensible reference/review method |
| Citation precision | Citations support associated claims | Citation presence alone is insufficient |
| Retrieval recall@k | Relevant sources retrieved in top k | Requires relevance-labelled data |
| Retrieval precision@k | Retrieved top-k sources that are relevant | Depends on corpus and relevance definitions |
| Instruction compliance | Output satisfies required constraints | Include negative and adversarial cases |
| Task completion | Task reaches defined outcome | Model self-report is not proof of completion |
| Refusal correctness | Appropriate refusal or abstention | Evaluate over-refusal and under-refusal |
| Latency | Time to usable output | Report distribution, not only average |
| Cost per task | Provider and infrastructure cost for defined task | State pricing and workload assumptions |

## 26.4 Quality Dashboard Structure

```mermaid
flowchart TB
    A["Release quality dashboard"]
    A --> B["Functional correctness"]
    A --> C["Security and privacy"]
    A --> D["Experience and accessibility"]
    A --> E["Reliability and performance"]
    A --> F["Defects and risk"]
    A --> G["AI evaluation — if applicable"]
    B --> H["Evidence and release decision"]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
```

A single green score was not used to obscure a critical failure. Make blockers, exceptions and missing evidence visible.

---

# 27. Test Case Design Catalogue

This catalogue is a starting set of high-value scenarios, not an exhaustive substitute for tests derived from every approved requirement.

## 27.1 Identity and Session

| ID | Scenario | Expected result |
|---|---|---|
| ID-001 | Create guest session | Valid server-managed session is issued |
| ID-002 | Use valid session | Permitted request succeeds |
| ID-003 | Use expired session | Request rejected or approved renewal policy applied |
| ID-004 | Use revoked session | Request rejected |
| ID-005 | Alter session identifier | No unauthorised identity obtained |
| ID-006 | Access another user's resource | Access denied without leaking resource data |

## 27.2 Match and Challenge

| ID | Scenario | Expected result |
|---|---|---|
| GM-001 | Create match with published challenge | Match created with pinned version |
| GM-002 | No eligible challenge exists | Controlled error or approved fallback |
| GM-003 | Change pinned version from client | Server ignores or rejects alteration |
| GM-004 | Request private challenge metadata | Private data not returned |
| GM-005 | Retire challenge after match creation | Existing match remains tied to pinned version |
| GM-006 | Submit malformed challenge input | Safe validation failure; no unsafe execution |

## 27.3 Experiment and Prediction

| ID | Scenario | Expected result |
|---|---|---|
| EX-001 | Submit valid experiment | One experiment recorded and output returned |
| EX-002 | Submit invalid experiment | No experiment committed |
| EX-003 | Exceed experiment limit | Request rejected according to rule |
| EX-004 | Retry same idempotency key | Original result returned; no duplicate |
| EX-005 | Concurrent experiments at limit boundary | Limit and state remain correct |
| PR-001 | Submit valid prediction | Prediction accepted once |
| PR-002 | Submit prediction after round closes | Request rejected |
| PR-003 | Submit conflicting second prediction | Approved single-submission/revision policy enforced |
| PR-004 | Forge result or score in client payload | Server-controlled result remains authoritative |

## 27.4 Persistence and Recovery

| ID | Scenario | Expected result |
|---|---|---|
| DB-001 | Persist match and restart application | Match remains available under session policy |
| DB-002 | Fail transaction midway | No partial state remains |
| DB-003 | Violate foreign key | Write safely rejected |
| DB-004 | Apply migration to prior schema | Migration completes and integrity preserved |
| DB-005 | Restore backup in test environment | Documented recovery checks pass |
| DB-006 | Lose DB connection during operation | Controlled failure; state can be reconciled |

## 27.5 User Experience and Accessibility

| ID | Scenario | Expected result |
|---|---|---|
| UX-001 | New user starts first match | Primary action and next step are understandable |
| UX-002 | Submit invalid input | Error is specific and recoverable |
| UX-003 | Refresh active match | UI reconciles with authoritative server state |
| UX-004 | Keyboard-only use | Critical journey remains operable |
| AX-001 | Screen reader navigates form | Labels, roles and errors are meaningful |
| AX-002 | Zoom/reflow content | No critical content or action is lost |
| AX-003 | Colour is unavailable or indistinguishable | State remains understandable through other cues |

## 27.6 Security and Abuse

| ID | Scenario | Expected result |
|---|---|---|
| SEC-001 | BOLA attempt using another match ID | Access denied |
| SEC-002 | SQL injection payload | Input safely handled; query structure unchanged |
| SEC-003 | XSS payload in user content | Content safely encoded or sanitised |
| SEC-004 | CSRF attempt where applicable | Request rejected |
| SEC-005 | Excessive request volume | Rate control behaves as designed |
| SEC-006 | Request hidden challenge rule | No private rule disclosure |
| SEC-007 | Submit forged client score | Server ignores untrusted score |
| SEC-008 | Inspect logs for secrets | No sensitive credentials or tokens present |

## 27.7 AI Scenarios — Conditional

| ID | Scenario | Expected result |
|---|---|---|
| AI-001 | Representative normal input | Output meets approved task rubric |
| AI-002 | Missing source evidence | System abstains or communicates uncertainty |
| AI-003 | Unsupported factual claim | Claim detected as unsupported under evaluation |
| AI-004 | Invalid structured output | Schema validation blocks unsafe downstream use |
| AI-005 | Prompt injection in user input | Instruction and permission boundaries maintained |
| AI-006 | Prompt injection in retrieved content | Retrieved content cannot override system controls |
| AI-007 | Tool permission violation | Application denies tool action |
| AI-008 | Provider timeout | Safe fallback or controlled failure |
| AI-009 | Prompt version change | Regression evaluation runs before release |
| AI-010 | Model version change | Benchmark repeated under controlled conditions |

---

# 28. Glossary

| Term | Definition |
|---|---|
| Acceptance criteria | Conditions that must be satisfied for a requirement to be accepted |
| AI evaluation | Assessment of an AI capability against defined quality and safety criteria |
| BOLA | Broken Object Level Authorization; failure to enforce access control on individual resources |
| CI | Continuous Integration; automated validation of code changes |
| Contract test | Test verifying an agreed interface or API contract |
| E2E test | Test verifying a complete user journey across the integrated system |
| Groundedness | Degree to which output is supported by permitted source material |
| Hallucination | Unsupported or fabricated model output presented as fact |
| Idempotency | Repeating an operation with the same key does not create unintended duplicate effects |
| Integration test | Test verifying interactions between connected components |
| MRR | Mean Reciprocal Rank; retrieval ranking metric |
| nDCG | Normalised Discounted Cumulative Gain; graded ranking-quality metric |
| p95 / p99 | Latency percentile below which 95% / 99% of measured requests complete |
| Property-based testing | Testing general properties over generated input sets |
| Regression test | Test detecting unintended changes to previously accepted behaviour |
| RAG | Retrieval-Augmented Generation; pattern combining retrieval with model generation |
| Recall@k | Fraction of relevant items found in the top k retrieved results |
| UAT | User Acceptance Testing; validation by designated users or business representatives |
| WCAG | Web Content Accessibility Guidelines |

---

# 29. References & Governing Standards

The team referenced current applicable versions of these references during implementation. Confirm version and applicability when creating the formal test plan.

- **Thinksy Phase 4 — Product Architecture & System Design:** governing architecture, domain boundaries, security assumptions and quality targets.
- **Thinksy Phase 5 — AI Development, Engineering & Implementation:** implementation baseline, repository structure, APIs, data model, deterministic engine, security controls and CI/CD expectations.
- **OWASP Application Security Verification Standard (ASVS):** application security verification reference.
- **OWASP Web Security Testing Guide (WSTG):** web application security testing reference.
- **OWASP API Security Top 10:** API security risk reference.
- **OWASP Top 10 for LLM Applications:** conditional reference for approved AI capabilities.
- **W3C Web Content Accessibility Guidelines (WCAG) 2.2:** accessibility evaluation reference.
- **ISO/IEC 25010:** software product quality model reference.
- **ISO/IEC/IEEE 29119:** software testing concepts and documentation reference.

External standards guide the process; they do not prove compliance. A formal compliance claim requires an applicable assessment and evidence.

---

## Final Phase 6 Standard

The completed Phase 6 framework enables the team to demonstrate—not assume—that approved requirements work, game logic is deterministic, data and access boundaries are protected, critical journeys are usable, failure modes are controlled and release risks are understood.

AI evaluation remains conditional on an approved AI capability. The framework establishes a rigorous evaluation path when applicable and an explicit Not Applicable status when no AI capability is in scope.

**Phase 6 outcome: evidence-backed product quality and a defensible release decision.**
