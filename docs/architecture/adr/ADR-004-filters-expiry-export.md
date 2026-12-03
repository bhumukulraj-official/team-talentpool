# ADR-004 — Deterministic filters, expiry enforcement and idempotent exports

- **Status:** Accepted
- **Context:** Job filters must be predictable, expired jobs must stop applications, and external apply clicks must not be confused with completed applications.
- **Decision:** Apply the approved location/skill normalization and literal filter semantics only to published/unexpired jobs. Enforce expiry in the query and again at application/click time. Record external apply clicks with an approved retry key and redirect only to allowlisted URLs; do not claim external completion. Generate application exports synchronously with an export ID, approved fields/resume access and spreadsheet-formula escaping.
- **Consequences:** Public behavior is testable and expired/unauthorized applications are rejected. The client must close filter/expiry/external/export rules. Semantic matching, ATS sync or conversion tracking requires new scope and privacy review.
