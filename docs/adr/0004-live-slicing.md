# ADR-0004: Live slicing with PrusaSlicer via CLI

- **Status:** Accepted
- **Date:** 2026-10-09
- **Decided by:** client meeting, approved by the team, course staff notified on 2026-10-19

## Context

The client wants requesters to see an estimated print time and weight for each model, so that a problem in the model or its parameters can be corrected immediately instead of discovered after submission. Estimating requires slicing the model.

## Options considered

| Option | Assessment |
|---|---|
| Background job, with the result delivered later (page update or email) | Requester cannot correct anything while on the page; needs a job queue and result delivery |
| **Synchronous slicing while the requester is on the page** | Immediate feedback; the request blocks until the slicer finishes |

## Decision

Run PrusaSlicer through its command line, synchronously, when the requester loads a model. The estimate is computed **per file**, with the selected infill and material choosing the slicer profile and the number of copies multiplying time and weight. The generated G-code is used only to extract statistics and is then deleted. It is never kept or used for printing.

The estimate is indicative. It never authorizes a print: that decision always belongs to the operator after a manual review.

## Consequences

- **Positive:** immediate feedback, no job infrastructure, and a simple mental model for the requester.
- **Cost:** the request is blocking, so a timeout must be defined and tested ([ADR-0002](0002-synchronous-backend.md)). The 15-second target comes from the client and was measured with PrusaSlicer, but it is a reference, not a contractual commitment.
- **Safeguard:** if the slicer is unavailable, estimate fields stay empty and the request can still be submitted.
- **Testing:** the slicer integration is tested against the real binary and the laboratory's profiles. Those tests are skipped when PrusaSlicer is not installed.
- **Open:** final timeout value and load tests.