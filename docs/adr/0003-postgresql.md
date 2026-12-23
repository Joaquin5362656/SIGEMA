# ADR-0003: PostgreSQL instead of SQLite

- **Status:** Accepted
- **Date:** 2026-12-02 (implemented 2–11 December 2026)
- **Decided by:** course staff (colloquium brief), approved by the team

## Context

SIGEMA started on SQLite: zero setup and a single file, which suited early development. The colloquium brief for deployment on the university's infrastructure requires **persistence in PostgreSQL**, with the database as an external service reached through configured credentials.

## Options considered

| Option | Assessment |
|---|---|
| Stay on SQLite | Does not meet the brief |
| **PostgreSQL** | Meets the brief; supports several processes and containers using the same database |

## Decision

Migrate to PostgreSQL. Development runs on 16.4; the schema targets **11.9 or newer**, the version to validate on SSTIC's side. The 12 incremental SQLite migrations were replaced by a single baseline, `0001_schema.sql`.

## Consequences

- **Positive:** a stronger schema: `timestamptz` columns with an explicit session time zone, identity columns, `CHECK` constraints on states and quantities, partial unique indexes and a SQL function for accent-insensitive search. See [data model](../architecture/data-model.md).
- **Cost:** the database becomes an external dependency with its own credentials, and local development needs a PostgreSQL instance.
- **Design impact:** the per-worker SQLite connection gave way to a shared connection pool ([ADR-0002](0002-synchronous-backend.md)).
- **Open:** compatibility with 11.9+ is still to be validated in the SSTIC test environment.