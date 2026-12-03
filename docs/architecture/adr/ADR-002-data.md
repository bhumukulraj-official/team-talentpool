# ADR-002 — PostgreSQL with moderated jobs and consented applications

- **Status:** Accepted
- **Context:** Only moderated/unexpired jobs may be public/applyable, applications/resumes must be access-controlled, and exports must not duplicate.
- **Decision:** Use PostgreSQL for `Employer`, `Job`, `ModerationEvent`, `Application`, `ExternalApplyClick`, `ExportBatch` and `AuditEntry`. Store job status/expiry and moderation history, consent with each application/click, and resume files privately by key. Enforce board/employer scope, unique application retry keys and unique export IDs.
- **Consequences:** Moderation and application evidence is auditable and retries are controlled. The client must approve retention and resume access. Exact constraints/indexes are set after TP-01 to TP-06 close.
