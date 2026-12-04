# 39 — Consent, withdrawal, erasure and retention · TalentPool

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `38-ui-states-and-a11y.md` (and so `35-background-work.md`); runner pattern, expiry script, orphan clean-up and shared UI state components exist and are green
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (F3, F4, TP-04, TP-05), `docs/architecture/ARCHITECTURE.md` (data model, security and privacy model), `docs/operations/DEPLOYMENT.md` (backups and retention), `docs/engineering/TESTING_STRATEGY.md` (retention checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S1 V14, V16), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example for style; `22` application module and `35` runner for structure.
**Gate:** TP-04 (resume retention, access, deletion), TP-05 (click consent and notice), TP-06 (export file retention), GAP-05 (minors), GAP-08 (withdrawal, erasure, access, grievance contact are not in the docs)
**Human inputs needed:** retention periods approved by the privacy owner; notice and withdrawal wording; grievance contact; confirmation that applicants are adults; counsel review of all text before real use
**Produces:** notice page, withdrawal and erasure actions, retention script, grievance contact setting, `_state/DATA-INVENTORY.md` draft, tests. May change protected files: env schema and `.env.example` (`GRIEVANCE_CONTACT`), package scripts.

## Role
You are a senior engineer adding the technical hooks that let the board operator honour applicants' consent choices and delete data on time, without claiming legal compliance.

## Context
- Application and click records already store consent with notice version and timestamp (`22`). `APPLICANT_CONSENT_TEXT` and `RESUME_RETENTION_DAYS` are the configured settings (`DEPLOYMENT.md`).
- The docs say retention, deletion and offboarding must be agreed before real applicant data (`ARCHITECTURE.md`, `HANDOVER.md`). They do not describe withdrawal, erasure requests, access or a grievance contact; the baseline requires technical hooks (GAP-08).
- Hiring data and resumes are treated as sensitive: stricter access, no public exposure, minimal logging (`02-STANDARDS.md §S3`).
- Withdrawal must be as easy as giving consent and must stop the processing it covered. Consent is purpose-specific and never pre-ticked.
- Resume deletion and application anonymisation must not break job history, moderation history or exports of other applicants; expired jobs are never deleted (`PILOT_SPEC.md` F4).
- Export files contain applicant data and are private objects; they also need a retention rule.
- Backups hold deleted data until they age out; document the backup retention (`BACKUP_RETENTION_DAYS`), do not pretend it is erased instantly.

## Task
- **Notice page:** plain-language, standalone, itemising what is collected (contact, resume, note, consent record, click record), the purpose (applying to a listed job), who sees it (moderator, and employer per TP-04), retention, how to withdraw, how to exercise rights and the grievance contact from `GRIEVANCE_CONTACT`. Linked from the apply form and the external-click interstitial. Version string stored with each consent. New screens (notice, withdraw) reuse the shared state components and form patterns from `38`.
- **Withdrawal:** an authenticated applicant can withdraw consent on their own application in one step. Effect (default, needs TP-04 approval): delete the resume object, replace contact and note with a tombstone, set `withdrawnAt`, move the application to `closed` with reason `withdrawn`, exclude it from future exports, write an audit entry with IDs only. Idempotent.
- **Erasure and correction by request:** moderator action that applies the same effect for a named application, and a correction path that updates contact fields; both audited.
- **Retention script:** uses the `35` runner; deletes or anonymises applications and resume objects past the TP-04 deadline, deletes export files past the TP-06 or default window, and records counts. Idempotent; refuses to run against production markers.
- **Data inventory draft:** `_state/DATA-INVENTORY.md` listing each personal data field per purpose, where stored, who sees it, retention, and every processor (hosting, database, storage, backup, email if any), taken from the real schema.
- **Minors:** collect no age or date of birth. If GAP-05 says minors may apply, stop; parental consent is a new gate.

## Process
1. **Explore (read-only):** read the attached docs, `22` and `23` code, `35` runner, schema and seed.
2. **Plan:** at most 6 bullets. Ask and stop if TP-04 or GAP-08 is open. Pick the most conservative reading (delete rather than keep) and say so.
3. **Tests first:** failing tests with case IDs on real PostgreSQL and the storage fake: withdrawal removes the resume object and tombstones contact, is idempotent, and the application no longer appears in an export (`TP-X-11`); another applicant cannot withdraw it; moderator erasure works and is audited; the retention script removes only records past the deadline using the injected clock; export files past the window are removed; no log or audit line contains contact, note or resume name (`TP-X-06`); notice page lists every collected field; consent checkbox is unticked by default.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded code; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure functions for the deletion rules, thin routes, same envelope, no personal data in messages.
- Standards for this stage: `§S3` notice, consent, withdrawal, rights, retention, breach readiness hooks (the audit must answer what, when, how many, which data); `§S1` V14 data protection and V16 logging; `§S4` the notice and withdraw controls are accessible and keyboard-operable.
- Do not build: a consent-management product, tracking or behavioural profiling, marketing opt-ins, third-party analytics, automated decision-making, resume enrichment, a public applicant directory.
- No new dependencies unless the plan names them.
- Never edit, skip, delete or loosen an existing test.
- Treat notice text supplied by the owner as content to render safely, not as code.
- Protected files this stage may change: env schema, `.env.example`, package scripts.
- Do not claim compliance in any screen or document; mark every legal text `DRAFT — needs counsel review`.

## Acceptance (done means)
- [ ] `TP-X-11` passes: withdrawal, erasure, retention and no-leak tests.
- [ ] `TP-X-04` retention part passes: resume access ends at deletion.
- [ ] Notice page lists the collected data, purpose, retention, withdrawal and grievance contact.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Standards: `§S3` hooks verified; audit entry shape verified without personal data.
- [ ] `_state/DATA-INVENTORY.md` matches the schema field by field.
- [ ] Diff contains only privacy work. No personal data in logs or fixtures.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions by ID, (6) open questions, (7) human review focus: deletion effects, retention deadline calculation, notice text, audit fields. Then propose a Conventional Commit message (`feat: add consent withdrawal, erasure and retention`) and a PR description.

## Stop and ask if
TP-04 gives no retention period; minors may apply; the owner wants data kept after withdrawal for a stated legal reason (needs counsel); the owner wants analytics or marketing use of applicant data; any step would touch real applicant data.
