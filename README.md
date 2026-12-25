# SIGEMA — Additive Manufacturing Management System

**A web system, written end to end in Rust, that manages and schedules 3D-printing jobs for a real university laboratory.**

**Read this README in:** [Español](README.es.md).

> This repository is a **case study**: architecture, design decisions, engineering process and lessons learned. It contains **no source code and no client data**.

---

## At a glance

| | |
|---|---|
| **Client** | Additive Manufacturing Laboratory (LMA), Department of Mechanical Engineering, University of Buenos Aires (FIUBA) |
| **Context** | Programming Workshop I (FIUBA), 2nd semester 2026. Team of 4. |
| **Language** | Rust, backend and frontend |
| **Size** | 7 crates, 39 REST endpoints, 211 automated tests (as of December 2026) |
| **Process** | Incremental delivery, 30 documented scope changes, requirements traceability matrix, risk register, CI on every change |
| **Status** | Academic delivery and defense on 2026-11-30; institutional-adaptation release (v1.1.0) on 2026-12-11. Prepared for deployment on the university's infrastructure; validation in its test environment is pending |

## Project timeline

- **September–October 2026 — Discovery and proposal.** The team started the project, met with the LMA to understand its workflow, and turned the findings into a proposal, initial scope and acceptance criteria.
- **October 2026 — First functional increment (R1 / MVP).** Delivered the public request form, model-file validation, initial slicing estimates and the ticket model.
- **November 2026 — Iterative delivery and academic handoff.** Successive releases added the operator workflow, ticket states, email notifications, printer scheduling, search, history and statistics. The team reviewed increments with the client and teaching staff; the final academic delivery and defense took place on 2026-11-30.
- **December 2026 — FIUBA infrastructure adaptation (R5).** After the academic handoff, the team adapted persistence and communication to PostgreSQL and REST, and completed container, SMTP, SSO, privacy and operational-documentation work. Version 1.1.0 was delivered on 2026-12-11; validation in SSTIC's test environment remained pending.

## Problem

The laboratory received 3D-printing requests through informal channels, which caused:

- **Incomplete or inconsistent requests** (material, infill, size, purpose of the part).
- **No traceability**: no single record of each job's state or of who did what.
- **Manual printer scheduling**, with no shared agenda.

## Solution

Two user profiles, two separate applications:

- **Requester (public, no account):** uploads one or more 3D models (STL, OBJ, 3MF), selects material and infill per file, describes the purpose of the part and leaves a contact email. Before submitting, the system runs the slicer **live** and shows an **estimated** print time and weight, clearly labeled as indicative.
- **Lab operator (internal portal):** reviews each ticket, analyses the part, accepts or rejects it with a reason, schedules it on a printer and moves it through its states until delivery.

**Core design principle:** the automatic estimate **never authorizes a print**. It is informative; the decision always belongs to the operator after a manual technical review.

Main features:

- Multi-file requests, with copies and status per file.
- Time and material estimation with PrusaSlicer, including a check that the part fits the printer.
- Ticket lifecycle: *New → Under review → Accepted / Rejected → Scheduled → Printing → Finished*.
- Per-printer agenda with movable blocks and support for printers that are out of service.
- Automatic email notifications at key milestones.
- Operator authentication with Google SSO restricted to the institutional domain, plus an audit trail.
- Unique ticket identifiers and full change history.

## Screenshots

All screenshots use fictitious demonstration data.

### Public request flow

The requester provides contact and purpose information, then configures each model file independently.

![Public request form with requester and print-purpose fields](img/public-request-form.png)

![Per-file material, infill and copy configuration](img/public-request-file-configuration.png)

### Operator workflow

The internal portal brings ticket status, requester information, print-file data and operator records together.

![Operator view of a ticket and its current workflow state](img/operator-ticket-overview.png)

![Print-file details and operator-record fields](img/operator-ticket-print-details.png)

### Scheduling and authentication

![Selecting a print slot in the printer's weekly agenda](img/printer-agenda-slot-selection.png)

![Google SSO sign-in for the operator portal](img/google-sso-login.png)

## Architecture

Three deployable processes plus shared crates, in a single Cargo workspace:

```mermaid
flowchart LR
  R[Requester] -->|HTTPS| PUB[sigema-public<br/>Leptos SSR]
  O[Lab operator] -->|internal network| INT[sigema-internal<br/>Leptos SSR]
  PUB -->|REST/JSON| BE[sigema-backend<br/>API /api/v1]
  INT -->|REST/JSON| BE
  INT -.->|OIDC| G[Google SSO]
  BE -.->|JWKS| G
  BE -->|SQL| DB[(PostgreSQL)]
  BE -->|CLI| SL[PrusaSlicer]
  BE -->|SMTP| M[Mail server]
```

| Crate | Responsibility |
|---|---|
| `sigema-public` | Request form, exposed to the internet |
| `sigema-internal` | Operator portal, internal network only |
| `sigema-backend` | Business logic, database, slicer, email and authentication |
| `sigema-protocol` | Types and DTOs shared across processes |
| `sigema-client` | HTTP client of the backend, used by both portals |
| `sigema-slicer` | PrusaSlicer integration |
| `sigema-log` | Shared logging |

Splitting the public and internal portals keeps the internet-facing surface minimal and the operator tools inside the university network.

This is a simplified view. [`docs/architecture/C4.md`](docs/architecture/C4.md) has the full C4 context and container diagrams and the request-submission flow; [`docs/architecture/data-model.md`](docs/architecture/data-model.md) has the ER model and its design notes.

## Quality attributes

| Attribute | How the design addresses it |
|---|---|
| **Security** | Public/internal split; operator access limited to the institutional Google domain; actions recorded in an audit trail |
| **Correctness** | Estimates never authorize printing; the slicer validates that each part fits the target printer before submission |
| **Deployability** | Full containerization with Docker Compose; `/health` endpoint for external monitoring; versioned SQL migrations |
| **Maintainability** | Workspace of small crates; one shared protocol crate as the single source of truth for DTOs; decisions recorded as ADRs |
| **Verifiability** | 211 automated tests, including integration tests against the database and the real slicer binary |

## Design decisions

Every significant decision is recorded as an ADR (context, alternatives, decision, consequences) in [`docs/adr/`](docs/adr/).

| ADR | Decision | Main driver |
|---|---|---|
| [0001](docs/adr/0001-rest-api-instead-of-custom-protocol.md) | From a **custom TCP protocol** to a **REST/JSON API over HTTP** | Colloquium requirements for deploying on the university's infrastructure (SSTIC): HTTP/REST behind a reverse proxy |
| [0002](docs/adr/0002-synchronous-backend.md) | **Synchronous backend** on a pool of worker threads; async only in the web portals | Course focus on explicit concurrency, plus blocking database and slicer operations; bounded worker pool makes resource use explicit |
| [0003](docs/adr/0003-postgresql.md) | From **embedded SQLite** to **external PostgreSQL** | Same requirements: persistence in PostgreSQL on the institutional infrastructure |
| [0004](docs/adr/0004-live-slicing.md) | **PrusaSlicer via CLI**, executed live when the request is submitted | Client request: let the requester fix problems immediately; reference target of about 15 seconds |
| [0005](docs/adr/0005-google-sso-for-operators.md) | From **in-house username/password** to **Google SSO** for operators | University requirements: Google SSO on the institutional domain and no self-managed credentials |

### How the runtime evolved

Three steps in two months, each one forced by a concrete constraint:

| Stage | Backend | Persistence | Portals ↔ backend |
|---|---|---|---|
| Until late Oct 2026 | Async (Tokio, `sqlx`) | Embedded SQLite | Custom TCP protocol |
| From 29 Oct 2026 | **Synchronous**: pool of 8 worker threads (configurable); each worker owns its SQLite connection | SQLite, 12 incremental migrations | Custom TCP protocol; the blocking client is called from the async portals through `spawn_blocking` |
| December 2026 | Same 8-worker model; workers share a **PostgreSQL connection pool**, taking one connection per request | External PostgreSQL, one baseline migration | **REST/JSON over HTTP**; async `reqwest` replaces the blocking client, so the `spawn_blocking` bridge disappears |

Two Rust details that shaped the design. First, `rusqlite::Connection` is `Send` but not `Sync`, so the compiler made sharing one connection across threads impossible and the per-worker ownership model followed from it. Second, every request handler runs inside `catch_unwind`: a panic is logged and answered with a 500 instead of killing a worker. For readers coming from Java/Spring: a fixed thread pool like Tomcat's, a connection pool like HikariCP, and an exception boundary at the controller level, with the borrow checker enforcing the sharing rules at compile time.

**The most instructive one is ADR-0001.** We started with a custom protocol over TCP. Once the colloquium requirements for the institutional deployment were set (2 December 2026), we migrated to REST/JSON over HTTP, together with the move from SQLite to PostgreSQL, in about ten days and after the main delivery. The cost was rebuilding the communication layer; the benefit was a service that can be deployed, monitored and operated with the university's standard tooling.

## Technology stack

| Area | Technology |
|---|---|
| Language | Rust (Cargo workspace) |
| Frontend | Leptos (server-side rendering) on Axum and Tokio |
| Backend | REST/JSON API (`tiny_http`), synchronous, worker-thread pool |
| Database | PostgreSQL, versioned SQL migrations |
| Email | `lettre` (SMTP); Mailpit in development |
| Authentication | Google OIDC, token validation with `jsonwebtoken` |
| Slicing | PrusaSlicer (bundled in the backend image) |
| Containers | Docker and Docker Compose |
| CI | GitHub Actions: build, tests and clippy on every change |

## Engineering process

Requirements → decisions → verification, all documented:

- **Agile, incremental delivery**: user stories and tasks on a Trello board, daily syncs, a weekly progress review with the teaching staff, and demos with the client after each increment (MVP first, then successive releases).
- **Meeting minutes** for every client meeting, with decisions and open items.
- **Requirements traceability matrix** linking each client requirement to features and tests.
- **Scope-change log**: 30 recorded changes, each with its rationale and impact.
- **Risk register** and a project plan (Gantt) compared against actual progress.
- **Branch and pull-request workflow**, with CI on every change and automated tests written alongside the code (TDD practices).
- **Local quality gate** (`scripts/build.sh`): formatting, build, tests and clippy with warnings treated as errors.

Anonymized sample: [`docs/process/scope-change-log-sample.md`](docs/process/scope-change-log-sample.md)

## My contribution

> Team project of four. This is what I personally built and owned.

I worked across the whole lifecycle, from the first discovery meetings with the laboratory to the deployment documentation for the university's infrastructure. My focus sat where requirements meet implementation: I kept the paper trail that made a changing scope manageable, and I implemented the parts where correctness matters most, authentication and search, with tests on the failure paths.

**Requirements and project control**

- Documented the discovery meetings and the client's decisions as minutes, and kept the project's control artifacts current: requirements traceability matrix, schedule with deviation tracking, risk register scored by exposure, and the scope-change log.
- Made every scope change explicit, with its reason, impact and decision. That is what let the team tell apart what was agreed, what was implemented and what was still open.

**Features I implemented**

- **Ticket search and history, end to end.** Filtered search by period, free text, state and responsible operator, from the protocol types and the backend query to the history screen. Accent-insensitive matching for Spanish ("Pérez" finds "Perez" and vice versa), with tests for filters, invalid date ranges and special characters.
- **Google SSO for operators.** Validation of Google ID tokens in the backend (signature, claims, institutional domain, nonce), the OIDC login flow and a hardened callback in the internal portal, an operator allowlist managed without passwords, and bootstrap of the first administrator. Tests cover rejection paths, edge cases and the full flow end to end. Failures of Google's token endpoint are reported as service unavailability, not as a rejected credential, so an outage is never mistaken for a wrong login.
- **Ticket notification emails.** Approval, rejection and completion emails on top of the team's mail outbox, with automated tests that check the generated messages.
- **Deployment documentation.** The operations guide for deploying on the university's infrastructure, and the traceability records for the institutional release.

**What this shows:** I can own a feature from the conversation with the client to the test that proves it, and I treat error paths and documentation as part of the work, not as an afterthought.

## Lessons learned

1. **Deployment is a first-class requirement.** A design that looks right in the abstract may not survive the real infrastructure.
2. **Rust changes how you design.** Ownership and borrowing force you to decide who owns each piece of data up front, something Java/Spring often hides behind the DI container and the garbage collector.
3. **A real client changes requirements, and that is normal.** Minutes, traceability and a change log turn those changes into explicit decisions instead of surprises.
4. **Integrating an external tool into an interactive flow demands care with time and failure.** Running the slicer live means thinking about timeouts, temporary files and useful error messages.
