# ADR-0001: REST/JSON over HTTP instead of a custom TCP protocol

- **Status:** Accepted
- **Date:** 2026-12-02 (implemented 2–11 December 2026)
- **Decided by:** course staff (colloquium brief), approved by the team

## Context

The first version of SIGEMA used a custom, message-based protocol over TCP between the web servers and the backend (numbered messages, one per operation). It satisfied the client's requirements and shipped as the main delivery on 2026-11-30.

On 2026-12-02 the course colloquium brief added an adaptation phase: deploy the system on the university's infrastructure (SSTIC). One of its six axes is **HTTP/REST communication behind a reverse proxy**. The brief also required PostgreSQL ([ADR-0003](0003-postgresql.md)), Docker Compose with Swarm compatibility, institutional email, file storage and reproducible documentation.

## Options considered

The brief limited the choice:

| Option | Assessment |
|---|---|
| Keep the custom TCP protocol | Does not meet the requirement: a reverse proxy and the university's standard monitoring work at the HTTP level |
| REST/JSON over HTTP | Meets the requirement |

**Retrospective comparison (not recorded as an option discussed at decision time):** keeping the custom protocol behind a TCP proxy might appear to preserve compatibility, but it would still fail the explicit HTTP/REST requirement and would not provide the standard HTTP routing and monitoring the institutional environment expected. It would add another protocol-specific component to deploy and operate without removing the transport mismatch. REST/JSON therefore addressed the requirement at the service boundary while allowing the team to retain the business logic and shared DTOs.

## Decision

Replace the protocol with a REST/JSON API under `/api/v1` using standard verbs and status codes. The backend uses `tiny_http`; the portals call it through `reqwest` (`sigema-client`). DTOs stay in the shared `sigema-protocol` crate. The API has 39 endpoints and a `/health` endpoint for monitoring.

## Consequences

- **Positive:** the services run behind the institutional reverse proxy with no published container ports, can be monitored with standard tooling, and can be tested with ordinary HTTP clients.
- **Positive:** the blocking TCP client, which the async portals had to call through `spawn_blocking`, was replaced by an async `reqwest` client, so that bridge disappeared.
- **Cost:** the communication layer between the portals and the backend was rebuilt in about ten days, after the main delivery.
- **Neutral:** business logic and the shared data types were unaffected.
- **Open:** validation in the SSTIC test environment, TLS and hostname of the proxy.
