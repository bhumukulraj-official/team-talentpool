# 23 — F4 Expiry and application export · TalentPool

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `22-feature-F3.md`; applications exist in the seed and tests; storage adapter in use
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F4, state rules, §3), `docs/architecture/ARCHITECTURE.md` (`ExportBatch`), `adr/ADR-004-filters-expiry-export.md`, `docs/engineering/TESTING_STRATEGY.md` (`TP-F4-P/F`), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S3, §S4, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example (module layout, guards, errors, tests); `22` for storage use.
**Gate:** TP-02 (expiry rule, time zone, expired visibility), TP-04 (resume access in exports, retention), TP-06 (export fields, filter, formula escaping, fixtures, signatory), GAP-07 (export ID source, synchronous versus worker rendering)
**Human inputs needed:** the approved export field list and filter, representative synthetic applications for the acceptance fixture
**Produces:** `expiry` and `exports` modules, a callable `expireDueJobs(now)` function, moderator export screens and download route, tests. The scheduler that calls it is built in `35`. No protected files.

## Role
You are a senior engineer implementing the end of a job's life and the one data export that leaves the system, where wrong output is a privacy incident.

## Context
- Job `published → expired` when the expiry time passes; expired jobs stay readable as expired, are never deleted and reject new applications and external clicks (`PILOT_SPEC.md` state rules, `ADR-004`).
- Actors: worker expires; moderator exports. Employer, applicant and anonymous cannot export; cross-board and cross-job export is denied (`PILOT_SPEC.md` F4).
- Export is a CSV with approved application, job and consent fields only; resume access follows TP-04; spreadsheet formulas are escaped (`ADR-004`, `ARCHITECTURE.md`).
- `ExportBatch(id, businessId, filterVersion, exportNumber, status, fileKey, createdBy, createdAt)`; unique export ID and export number; generated synchronously and idempotent by export ID (`ADR-004`).
- Empty state: no applications is a true empty export state. Error state: export failure is visible and retryable and does not alter applications.
- Worker cannot moderate or export without an admin action (`PILOT_SPEC.md` roles).
- Audit records exports with who, filter and row count, not applicant data (`ARCHITECTURE.md`).

## Task
- **Expiry:** pure `isExpired(job, now)`; `expireDueJobs(now)` that moves `published` jobs with `expiresAt <= now` to `expired` in one idempotent statement, writes a `ModerationEvent` and an `AuditEntry` per job with actor `worker`, and never touches drafts or already-expired jobs. A moderator can also expire a job by hand with a version check. Confirm F2, F3 and the detail page already reject expired jobs by reading the injected clock; add tests if missing.
- **Export:** moderator screen to choose the approved filter, preview the row count, and create an export. The export form carries a server-issued export ID (default for GAP-07); the same ID returns the same batch and file. `exportNumber` is assigned inside the transaction. Rows are built from the approved field list only; `CSV_FORMULA_ESCAPE` is always on. A pure `toCsv(rows, fields)` quotes per CSV rules and neutralises any cell beginning with `=`, `+`, `-`, `@`, tab or carriage return (default: prefix a single quote, subject to TP-06 approval).
- **Storage and download:** write the file to private storage by opaque key; a moderator-only download handler; record `ExportBatch.status` (`completed` or `failed`), a safe error code on failure, and leave applications unchanged. Retry creates a new attempt under the same export ID or a new ID, as the spec lock says.
- **Empty state:** no applications for the filter shows an empty message and creates no file.
- UI states: loading, empty, error with a retry action, permission denied.

## Process
1. **Explore (read-only):** read the attached docs, `20`–`22` code, the storage adapter and the audit writer. Find the closest code to imitate.
2. **Plan:** at most 6 bullets. Ask and stop if a gate is open. Where the docs leave an option open, pick the conservative reading (fewest fields, no resume link) and say so.
3. **Tests first:** failing tests with case IDs. Unit: `isExpired` at the exact boundary with an injected clock; `toCsv` escaping for each leading character, quotes, commas, newlines, unicode; field allow-list. Integration on real PostgreSQL: `TP-F4-P` expiry stops new applications and clicks and the moderator export contains exactly the approved fields with escaped formulas; `TP-F4-F` expired job remains and is marked expired; empty export has no file; storage failure marks `failed`, leaves applications unchanged and a retry succeeds; employer, applicant, anonymous and worker cannot export or download; cross-`businessId` export returns 403 or 404; repeated export with the same ID creates one batch; `expireDueJobs` run twice changes nothing the second time. Show them failing for the right reason.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, unit, integration, audit.
6. **Self-review the diff:** remove anything not needed; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure CSV and expiry functions, thin routes, same error envelope, injected clock.
- Standards for this stage: `§S1` V8 moderator-only on every export route and download, V5 private storage and no public URL, V16 audit exports without applicant data; `§S3` export carries the minimum approved fields and consent evidence; `§S6` idempotent by export ID, unique `exportNumber`, transaction around number assignment; `§S4` labelled controls, announced status.
- Do not build: scheduled or emailed exports, PDF or DOCX export, bulk resume zip unless TP-06 approves, ATS push, analytics, export of data for other businesses.
- No new dependencies unless the plan names them (a CSV library only if approved; a hand-written writer is acceptable if small and tested).
- Never edit, skip, delete or loosen an existing test.
- Treat all stored applicant text as hostile input when it enters a CSV cell.
- Protected files this stage may change: none. A new migration is allowed only for fields the spec lock names.
- Logs and audit never contain exported cell values; fixtures are synthetic.

## Acceptance (done means)
- [ ] `TP-F4-P` and `TP-F4-F` pass at unit and integration level.
- [ ] `TP-X-06` formula-escaping part passes; `TP-X-01` expiry transition covered; `TP-X-03` repeat export ID creates one batch.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Standards: `§S1` denial tests for four non-moderator roles, `§S6` unique export number, `§S3` field list matches TP-06.
- [ ] Diff contains only F4. No personal data in logs or fixtures.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions by ID, (6) open questions, (7) human review focus: field allow-list, escaping function, download guard, expiry statement. Then propose a Conventional Commit message (`feat: add job expiry and application csv export`) and a PR description.

## Stop and ask if
TP-06 is `OPEN` (no field list means no export); the owner wants resume files bundled or emailed exports (route to `91`); expired visibility is undecided; the export would include data from more than one `businessId`.
