# ADR-0002: Synchronous backend on a worker-thread pool
 
- **Status:** Accepted
- **Date:** 2026-10-29 (date of the refactor from async to synchronous)
- **Decided by:** team
 
## Context
 
The backend was first written as an async service (Tokio, `sqlx`, SQLite). Its work is mostly blocking by nature: database access and PrusaSlicer running as an external process. The web portals (`sigema-public`, `sigema-internal`) are Tokio/Axum/Leptos applications that call the backend through a client.
 
The proposal emphasized the concurrency primitives covered by the course—threads, channels and sockets—rather than an asynchronous backend runtime. The implementation also had a practical constraint: database access and launching PrusaSlicer are blocking operations. An async backend would still need to isolate those calls and bound their concurrency. The team therefore chose a fixed worker pool to keep admission and resource use explicit, while leaving async I/O at the web-portal boundary. The project records this as an architectural rationale; it does not record a separate course rule prohibiting async.
 
The PostgreSQL client (`postgres` crate) exposes a blocking API while running Tokio internally. The project proposal flagged this as a risk to confirm with the course staff.
 
## Options considered
 
| Option | Assessment |
|---|---|
| Keep the async backend | Better concurrency per thread, but async spreads through every layer and surrounds work that blocks anyway |
| **Synchronous backend on a worker-thread pool** | One code path per request; matches the blocking database client and slicer subprocess |
 
## Decision
 
The backend and `sigema-slicer` are synchronous. A fixed pool of worker threads serves requests (default 8, configurable with `SIGEMA_BACKEND_WORKERS`). Async code is confined to the web portals and to `sigema-client` (`reqwest`).
 
- **Panic isolation:** each request handler runs inside `catch_unwind`; a panic is logged and answered with a 500, so a faulty request cannot take a worker down.
- **Database connections:** while on SQLite, each worker owned its connection, since `rusqlite::Connection` is `Send` but not `Sync` and could not be shared across threads. With PostgreSQL ([ADR-0003](0003-postgresql.md)) the workers share a connection pool: a connection is taken for one request, put back afterwards, and replaced if it has died.
 
## Consequences
 
- **Positive:** simpler request handlers and error handling, with no async boundary between the HTTP layer, the database and the slicer; failure of one request is contained.
- **Positive:** the compiler enforced the sharing rules. The `Send`/`Sync` constraints on the connection drove the ownership model instead of being discovered at runtime.
- **Cost:** a blocking request holds a worker for its whole duration. The live slicing request ([ADR-0004](0004-live-slicing.md)) is the longest, so concurrent slicing is bounded by the number of workers.
- **Open:** the expected request volume has not been confirmed with the client, so the worker and pool sizes are not yet validated against real load.
 
