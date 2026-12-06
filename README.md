# Thinksy

**Explore. Experiment. Reason.**

Thinksy is a browser-based deterministic reasoning game. Players investigate a hidden system by submitting inputs, observing outputs, comparing clues, and predicting the rule behind the system. The project explores how experimentation and pattern recognition can make reasoning feel like an interactive game.

This repository contains the product-lifecycle documentation and a runnable local prototype. The prototype includes a Node.js server, browser interface, persistent JSON data, and automated tests.

> **Repository status:** The included application is a **local prototype**. It is not presented as a live or production deployment. The test suite was run against this repository snapshot: **19 tests passed, 0 failed**. This result does not establish production readiness, security assurance, or real-world user outcomes.

## Contents

- Product workflow
- Core principles and game modes
- Current status and evidence
- Repository map
- Choose your starting point
- Run the prototype
- Configuration and environment variables
- Data storage
- Tests and verification
- Architecture at a glance
- Security and privacy
- Limitations and non-goals
- Contributing and licensing
- Roadmap and developer resources

## Product workflow

The intended player workflow is:

1. Open Thinksy and review the How to Play guide.
2. Start a game and choose a mode.
3. Choose a difficulty where the selected mode allows it.
4. Enter a match and inspect the clues available for each round.
5. Submit inputs, observe the system’s outputs, and use the evidence to infer its rule.
6. Commit a prediction and review the round or match result.
7. Start another match or return to the home screen.

Thinksy is designed around a deterministic reasoning loop: **Experiment → Observe → Compare → Infer → Predict**.

## Core principles

- **Deterministic gameplay:** the same valid action in the same game state should produce a consistent result.
- **Evidence-led reasoning:** players use clues and outputs to infer the hidden rule rather than relying only on intuition.
- **Server-side authority:** the server validates gameplay actions, scoring, and timed-round outcomes.
- **Readable feedback:** game states, clue budgets, outcomes, and errors should be understandable.
- **Progressive challenge:** practice and match modes offer different levels of pressure and difficulty.
- **Honest product claims:** prototype functionality, test results, and production status are reported separately.

### Game modes

- **Practice:** untimed play with the Easy clue set.
- **Classic:** a five-round match with Easy, Medium, or Hard difficulty.
- **Time Trial:** Hard difficulty with a 90-second round timer.

Classic difficulty settings documented in the prototype:

| Difficulty | Clues | Time per round |
|---|---:|---:|
| Easy | 7 | 3 minutes |
| Medium | 10 | 2 minutes |
| Hard | 15 | 90 seconds |

Practice has no timer. The server enforces the timer for timed modes.

## Current status and evidence

The repository contains a runnable local prototype and product-lifecycle documentation. The prototype includes a home screen, match setup, gameplay, server-side game rules, user-profile and progression features, and automated test coverage.

| Area | Evidence status |
|---|---|
| Local browser prototype | Present in the repository |
| Node.js HTTP server and game API | Present in the repository |
| Practice, Classic, and Time Trial rules | Covered by implementation and tests |
| JSON-backed profile and progression data | Implemented using `data/db.json` |
| Google sign-in | Prototype/simulated flow; do not treat as verified production OAuth |
| Automated tests | **19 passed, 0 failed** in a run against this repository snapshot |
| Live deployment | No verified live URL supplied |
| Production readiness | Not established |
| License | No license file found in the supplied repository |

The test run verifies the included automated checks in the local environment. It does not prove production security, scalability, deployment, or user adoption.

## Repository map

The repository is organised around the product lifecycle. The runnable prototype is nested inside Phase 3 rather than at the repository root.

```text
X1-Thinksy/
├── README.md
├── CONTRIBUTING.md
├── Phase 1 - Problem Discovery & Research.md
├── Phase 2 - Product Strategy & Definition.md
├── Phase 3 - Product Design UX UI & Experience Architecture/
│   ├── Phase 3 - Product Design UX UI & Experience Architecture.md
│   └── Thinksy Prototype/
│       ├── README.md
│       ├── package.json
│       ├── server.js
│       ├── app.js
│       ├── index.html
│       ├── styles.css
│       ├── favicon.svg
│       ├── data/
│       │   └── db.json
│       └── tests/
│           ├── app.test.js
│           └── gamification.test.js
├── Phase 4 - Technical Research AI Research Data Strategy & System Architecture.md
├── Phase 5 - AI Development Engineering & Implementation.md
├── Phase 6 - Testing AI Evaluation Validation & Quality Assurance.md
├── Phase 7 - Business Model Monetisation & Commercial Strategy.md
├── Phase 8 - Go-to-Market Marketing & Distribution.md
├── Phase 9 - Deployment Production & Release Management.md
├── Phase 10 - Open Source Technical & Developer Documentation.md
├── Phase 11 - Product Performance Evaluation & Iteration.md
└── Phase 12 - Product Case Study, Evaluation & Publication.md
```

## Choose your starting point

| If you want to… | Start with |
|---|---|
| Understand the product and lifecycle | `README.md` and Phases 1–12 |
| Review problem discovery and research | `Phase 1 - Problem Discovery & Research.md` |
| Understand product strategy and scope | `Phase 2 - Product Strategy & Definition.md` |
| Explore UX and run the browser prototype | `Phase 3 - Product Design UX UI & Experience Architecture/` |
| Run the application and inspect its files | `Phase 3 - Product Design UX UI & Experience Architecture/Thinksy Prototype/` |
| Review technical research and architecture | `Phase 4 - Technical Research AI Research Data Strategy & System Architecture.md` |
| Follow engineering decisions | `Phase 5 - AI Development Engineering & Implementation.md` |
| Review quality strategy and evidence | `Phase 6 - Testing AI Evaluation Validation & Quality Assurance.md` |
| Review business and go-to-market thinking | Phases 7 and 8 |
| Understand production readiness boundaries | `Phase 9 - Deployment Production & Release Management.md` |
| Review developer documentation requirements | `Phase 10 - Open Source Technical & Developer Documentation.md` |
| Review product evaluation and iteration | `Phase 11 - Product Performance Evaluation & Iteration.md` |
| Read the case study and publication plan | `Phase 12 - Product Case Study, Evaluation & Publication.md` |

## Run the prototype

The application lives in:

`Phase 3 - Product Design UX UI & Experience Architecture/Thinksy Prototype/`

Run all commands from that directory.

### Prerequisites

- Node.js 18 or newer
- npm (bundled with Node.js)
- A modern browser

The prototype has no third-party npm dependencies. The Node.js server is required for its `/api/*` endpoints; do not open `index.html` directly or use a static-only preview.

### Install and start

From the repository root:

```bash
cd "Phase 3 - Product Design UX UI & Experience Architecture/Thinksy Prototype"
npm start
```

Open [http://localhost:3000](http://localhost:3000).

To stop the server, press `Ctrl+C` in the terminal running it.

### Available package scripts

| Command | Purpose |
|---|---|
| `npm start` | Start the Node.js server |
| `npm test` | Run the automated test suite with Node’s test runner |

The package declares Node.js `>=18`. No build, lint, or type-check script is declared in the prototype’s `package.json`.

## Configuration and environment variables

The prototype does not require environment variables for its documented local start or test commands. No `.env.example` file is included in the prototype.

The server uses its local configuration and the included JSON data file. Do not add real credentials or secrets to source files. The Google sign-in experience is a prototype flow and should not be treated as production authentication.

## Data storage

The prototype persists application data in:

`Phase 3 - Product Design UX UI & Experience Architecture/Thinksy Prototype/data/db.json`

This is local JSON-file persistence, not PostgreSQL or a managed database. The repository does not include a database schema or migration system, so no database provisioning or migration command is required for the current prototype.

Before experimenting with data changes, make a backup of `data/db.json`. Do not use real personal or production data in this local prototype.

## Tests and verification

Run the test suite from the prototype directory:

```bash
npm test
```

**Latest verified run for this README:** executed against the supplied repository snapshot in a local environment with Node.js 22.16.0 and npm 10.9.2.

| Result | Count |
|---|---:|
| Tests passed | 19 |
| Tests failed | 0 |
| Exit status | 0 |

The tests cover the HTTP API, game rules, modes, server-side timeout handling, clue rules, scoring, match completion, frontend flow, viewport behaviour, navigation, and progression-related API behaviour.

Re-run the command after making changes. A passing local suite is not a substitute for separate security, accessibility, performance, deployment, or production-readiness reviews.

## Architecture at a glance

The prototype uses a small, dependency-free Node.js server and browser-based frontend. The server exposes the game API and owns game-rule evaluation, scoring, and timed-round handling. The browser renders the interface and sends player actions. Local application data is stored in a JSON file.

```mermaid
flowchart LR
    Player[Player] --> Browser[Browser UI<br/>HTML · CSS · JavaScript]
    Browser -->|HTTP /api requests| Server[Node.js server]
    Server --> Rules[Game rules<br/>scoring · timers]
    Server --> Store[(data/db.json)]
    Rules --> Server
    Server -->|JSON responses| Browser
```

This diagram describes the included local prototype, not a production deployment.

### Main application files

| File | Responsibility |
|---|---|
| `index.html` | Application shell |
| `styles.css` | Visual system, animation, and responsive layouts |
| `app.js` | Client-side screen flow and interactions |
| `server.js` | HTTP API, game rules, scoring, and timers |
| `data/db.json` | Local JSON-backed application data |
| `tests/app.test.js` | HTTP, gameplay, frontend, and usability checks |
| `tests/gamification.test.js` | Profile, leaderboard, rewards, and progression API checks |
| `QA_REPORT.md` | Feature and QA notes |

## Security and privacy

The prototype is not represented as security-audited or production-ready. Use synthetic data and avoid entering sensitive personal information.

- Do not expose private credentials or production data in source files.
- Treat the included Google sign-in flow as a prototype/simulated flow, not verified production OAuth.
- Do not expose the local JSON data file through a public deployment.
- Review and test authentication, authorization, input validation, data handling, and deployment controls before using real user data.

No dedicated `SECURITY.md` or verified private vulnerability-reporting address was found in the supplied repository. For a suspected vulnerability, do not post exploit details or sensitive data in a public issue. Contact the repository maintainer privately through GitHub and request a secure reporting channel.

## Limitations and non-goals

- The included application is a local prototype; no live deployment URL is verified.
- Persistence is file-based JSON, not a production database.
- The sign-in experience is a prototype flow and does not establish production Google OAuth.
- The repository does not establish production security, operational reliability, scalability, or validated product-market fit.
- Automated test success does not certify every workflow or production condition.
- No measured adoption, retention, revenue, or user outcomes are claimed.
- The documented product direction prioritises deterministic reasoning gameplay; AI is not required for authoritative game outcomes.

## Contributing and licensing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the contribution process. Community pull requests are directed to the `x1-thinksy-stack` branch, not `main`. Contributions may include research, product strategy, gameplay mechanics, UX, technical architecture, testing, and constructive feedback.

The repository does not include a `LICENSE` file. **License status is unconfirmed.** Do not assume that the code or documentation is licensed for reuse, redistribution, or commercial use until the maintainer adds and confirms the applicable license.

## Roadmap and developer resources

The product lifecycle is documented across Phases 1–12. The current repository evidence supports a local prototype and a set of lifecycle documents; it does not establish a production release.

Useful resources:

- `Phase 3 - Product Design UX UI & Experience Architecture/Thinksy Prototype/README.md` — prototype-specific run instructions and player flow
- `Phase 3 - Product Design UX UI & Experience Architecture/Thinksy Prototype/QA_REPORT.md` — feature and QA notes
- `Phase 6 - Testing AI Evaluation Validation & Quality Assurance.md` — quality strategy and evidence standards
- `Phase 9 - Deployment Production & Release Management.md` — deployment model and release-readiness requirements
- `Phase 10 - Open Source Technical & Developer Documentation.md` — developer documentation standards
- `CONTRIBUTING.md` — community contribution process

**Follow the journey on Twitter/X:** [@retxsh](https://x.com/retxsh)
