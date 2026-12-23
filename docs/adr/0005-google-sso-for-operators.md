# ADR-0005: Google SSO with an operator allowlist

- **Status:** Accepted
- **Date:** 2026-12-09 (requirements received 2026-12-02)
- **Decided by:** university requirements, approved by the team

## Context

The internal portal originally used a local login with a password. The university's requirements for deploying a new system ask for **Google SSO restricted to the institutional domain** and for **avoiding self-managed credentials**, so that the portal integrates with the existing identity infrastructure.

## Options considered

| Option | Assessment |
|---|---|
| Keep local username and password | Does not meet the requirements; the system would store and protect passwords |
| **Google OIDC, institutional domain only** | Meets the requirements; identity is delegated to the university |

## Decision

Operators sign in with Google (OpenID Connect) using an account of the institutional domain. Being a valid account is not enough: the operator's email must also be on an **allowlist** in the `users` table, active and not deleted.

- `google_sub` (Google's permanent account id) is linked on the first login.
- A single permission exists: `is_admin`, which manages the other operators.
- The first allowlisted user is promoted to administrator (bootstrap).
- Removing an operator is logical (`deleted_at`) and clears `google_sub`, so tickets keep pointing at the same row and the person can return with a new account.
- Sessions expire after a configurable time, checked on every request, and end earlier on logout or when the user is disabled or deleted.
- No passwords are stored. A Google mock supports development and tests.

## Consequences

- **Positive:** no password storage, reset or recovery flow; account lifecycle follows the institutional accounts; audit trail by operator.
- **Cost:** a dependency on Google availability and on registering the OAuth application with a production redirect URI.
- **Open:** registering the application and agreeing the redirect URI with SSTIC, testing with real credentials, and defining the policy for removing accounts.