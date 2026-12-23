# Scope-change log: sample

Excerpt of the project's scope-change log (3 of 30 entries), translated and trimmed. Every change is traced to a requirement and recorded with its reason, impact and decision, so that scope never moves silently.

| ID | Date | Change | Requirements | Decision |
|---|---|---|---|---|
| CHG-04 | 2026-10-09 | Live, synchronous slicing | REQ-23 | Approved by the team |
| CHG-27 | 2026-12-02 | Adaptation to the university's deployment infrastructure | REQ-29, REQ-31 to REQ-36 | Defined by course staff, approved by the team |
| CHG-28 | 2026-12-09 | Google SSO with an operator allowlist | REQ-14b, REQ-37 | Approved by the team |

---

### CHG-04 — Live, synchronous slicing

- **Description:** slicing runs synchronously while the requester is on the page, not in the background.
- **Reason:** immediate corrections; the client's reference is 15 seconds.
- **Scope impact:** changes the user experience, the processing model and the time limit.
- **Technical impact:** blocking request; the timeout must be defined and tested.
- **Decision:** agreed in the client meeting on 2026-10-09, approved by the team, course staff notified on 2026-10-19.
- **Open:** final timeout value and load tests.
- **Resulting ADR:** [ADR-0004](../adr/0004-live-slicing.md).

### CHG-27 — Adaptation to the university's deployment infrastructure

- **Description:** align the system with the six axes of the colloquium brief: PostgreSQL persistence; HTTP/REST behind a reverse proxy; containerization with Docker Compose and Swarm compatibility; institutional email with a development mail catcher; file storage and resource estimation; reproducible technical documentation.
- **Reason:** the course added an adaptation phase for deploying on the university's infrastructure, with requirements the original system did not meet.
- **Scope impact:** a new phase (2026-12-02 to 2026-12-11) and a new release; it does not reopen phase 1, closed on 2026-11-30.
- **Technical impact:** SQLite to PostgreSQL migration; REST/JSON API replaces the custom protocol; Compose deployment without published ports; configurable SMTP with secrets; volumes for files.
- **Decision:** defined by course staff, approved by the team, tutor notified on the same day.
- **Resulting ADRs:** [ADR-0001](../adr/0001-rest-api-instead-of-custom-protocol.md), [ADR-0003](../adr/0003-postgresql.md).
- **Open:** validation in the SSTIC test environment; proxy hostname and TLS; resource estimation with the client.

### CHG-28 — Google SSO with an operator allowlist

- **Description:** replace the local password login with Google SSO restricted to the institutional domain, with an operator allowlist, administrator role, bootstrap of the first operator and logical removal of users. No local passwords are stored.
- **Reason:** the university's requirements ask for Google SSO on the domain and for avoiding self-managed credentials.
- **Technical impact:** `users` table with email, Google account id, active, admin and deletion fields; OIDC flow and ID-token validation; a Google mock for development.
- **Decision:** approved by the team on 2026-12-09; implemented 2026-12-09 to 2026-12-11, with tests for rejection and callback paths.
- **Open:** register the application with Google and agree the production redirect URI with SSTIC; policy for removing accounts.
- **Resulting ADR:** [ADR-0005](../adr/0005-google-sso-for-operators.md).