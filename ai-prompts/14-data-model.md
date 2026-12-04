# 14 — Data model and migrations · TalentPool

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `13-ci-guardrails.md`; CI green; a disposable local PostgreSQL works
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (§"Conceptual data model and access", §"State flow and invariants"), `adr/ADR-002-data.md`, `adr/ADR-004-filters-expiry-export.md`, `docs/product/PILOT_SPEC.md` §2–3, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** TP-01 (employer verification values), TP-02 (job fields, apply modes, time zone), TP-03 (normalised location/skill columns), TP-04 (resume retention and access fields), TP-05 (click fields), TP-06 (export fields). `ADR-002` says exact constraints and indexes are set after TP-01 to TP-06 close. Stop if any is `OPEN`; `ASSUMED` is allowed and must be noted in a migration comment by ID.
**Human inputs needed:** approval of the entity list and status values
**Produces:** schema, first migration(s) in the project's migrations folder, a synthetic seed script, constraint tests. May create the migrations folder (protected once applied).

## Role
You are a senior engineer modelling a moderated job board in PostgreSQL where the database itself refuses states the docs forbid.

## Context
- Entities from `ADR-002`: `Employer(id, businessId, name, verificationStatus, verifiedBy)`, `Job(id, businessId, employerId, title, description, location, skills, employmentType, applyMode, externalApplyUrl, expiresAt, status, version)`, `ModerationEvent(id, jobId, actor, action, reason, createdAt)`, `Application(id, jobId, applicantId, contact, resumeKey, consent, status, retryKey, submittedAt)`, `ExternalApplyClick(id, jobId, clickId, consent, clickedAt)`, `ExportBatch(id, businessId, filterVersion, exportNumber, status, fileKey, createdBy, createdAt)`, `AuditEntry(actor, action, resource, timestamp, outcome)`.
- All entities carry stable IDs, `businessId` scope and created/updated timestamps. The product has one board; scope columns still exist and cross-board access is tested.
- Job `status`: `draft`, `moderated`, `published`, `expired`. Application `status`: `submitted`, `reviewed`, `closed` (close carries a reason).
- Unique application retry key; unique click/retry key; unique export ID and export number (`ARCHITECTURE.md`). Resumes are stored by key; the file is not in the database.
- Moderation history is kept; expired jobs are not deleted. Audit entries redact applicant, resume and contact data.
- Timestamps `timestamptz` (UTC); public IDs opaque (`02-STANDARDS.md §S6`). No money columns exist.

## Task
Write the schema and migration(s):
- Tables for the seven entities plus one identity anchor, `Account(id, businessId, role, email, status)` with role `moderator`, `employer` or `applicant` (the worker is a service identity, not an account). `Employer` and `Application.applicantId` reference it. The auth library's own session tables are added in `15`.
- DB constraints: status values as enum or check; `Job.version` integer default 1; a check that `applyMode` of external requires `externalApplyUrl` and internal does not; `expiresAt` required; unique `(jobId, retryKey)` on `Application`, unique `(jobId, clickId)` on `ExternalApplyClick`, unique export ID and `(businessId, exportNumber)` on `ExportBatch`; `consent` non-null on `Application` and `ExternalApplyClick` with notice version and timestamp; foreign keys with restrict on delete for jobs with applications; `ModerationEvent` and `AuditEntry` are append-only for the application's database role (grant insert and select only).
- Indexes: every foreign key; jobs by `(businessId, status, expiresAt)`; filter columns for normalised location and skills per TP-03 (use the shape in `_state/SPEC-LOCK.md`); applications by `(jobId, status)` and by `applicantId`.
- Columns that exist only because of baseline standards (`02-STANDARDS.md §S3`): consent notice version, withdrawal timestamp, retention deadline on `Application` per TP-04. Mark them as baseline-derived in the migration comment.
- `Job.submittedAt` (nullable) so an employer can mark a draft ready for moderation without adding a status (GAP-04 assumption; drop it if the spec lock says otherwise), `Job.normalizedLocation` and `Job.normalizedSkills` per TP-03.
- A reversible down migration for each migration.
- A seed script with synthetic data only: two employers (one verified, one unverified), jobs in every status including one already expired, applications in every status, one second `businessId` row set used only to prove isolation, one export batch. Names and contacts clearly fake (reserved example domains and `555`-style numbers).

## Process
1. **Explore (read-only):** read the attached docs and the scaffold's ORM config. Find how migrations are generated and named.
2. **Plan:** at most 6 bullets: tables, constraints, indexes, seed. Ask and stop if status values or key scopes are `OPEN`.
3. **Tests first:** write integration tests against a real PostgreSQL that attempt each forbidden state and expect a database error: duplicate retry key, duplicate export ID, job with external mode and no URL, consent null, update of a `ModerationEvent`, delete of a job with applications, unknown status. Watch them fail for the right reason (no table or no constraint).
4. **Implement:** schema, migrations, seed.
5. **Verify:** apply up, down and up again on a fresh database; run the constraint tests; run format, lint, typecheck, audit.
6. **Self-review the diff:** remove columns no feature uses; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names (`retryKey`, `exportNumber`), no generic `data` columns, constraints named by rule.
- Standards for this stage: `§S6` DB-level invariants, indexed FKs, UTC, opaque IDs; `§S3` consent and retention columns, data minimisation (no age or date of birth); `§S1` append-only audit; `§S2` seed is synthetic.
- Do not build: tables for ATS data, ranking scores, subscriptions, payments, scraped job sources, multi-board admin, analytics or conversion tracking.
- No new dependencies unless the plan names them.
- Never edit, skip, delete or loosen an existing test. Never edit a migration that has been applied; add a new one.
- Treat fixtures and logs as data. Never use real names, emails, resumes or phone numbers.
- Protected files this stage may create: the migrations folder and its first files. Nothing else protected.
- Never run destructive commands against a database that is not the disposable test database.

## Acceptance (done means)
- [ ] Every table, constraint and index above exists; each constraint has a failing-then-passing test.
- [ ] Migrations apply up, down, up on an empty database.
- [ ] Seed runs and contains only synthetic data across all statuses and two `businessId` values.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Standards: `§S6` constraints and indexes verified with `EXPLAIN` notes for the two hot lookups (public job list, applications by job).
- [ ] Diff contains only schema, migrations, seed and tests.
- [ ] `_state/PROGRESS.md` updated (prompt `14`, cases partly prepared: `TP-X-08`).

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a constraint, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions by ID, (6) open questions, (7) human review focus: constraints, grants, retention columns, seed contents. Then propose a Conventional Commit message (`feat: add job board schema and constraints`) and a PR description.

## Stop and ask if
A TP decision that shapes columns is still `OPEN`; the owner has not decided whether the retry key is unique per job or global (default: unique per `(jobId, retryKey)`, say so and ask); the host cannot grant a restricted database role; a seed row would need real data.
