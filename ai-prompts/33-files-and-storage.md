# 33 — Resume and export file hardening · TalentPool

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `23-feature-F4.md`; resume upload, resume download and CSV export already work
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (security and privacy model), `adr/ADR-002-data.md`, `docs/operations/DEPLOYMENT.md` (resume and export environment names, backups), `docs/engineering/TESTING_STRATEGY.md` (security checks), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 file handling, §S3, §S5), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example for style; `22` upload and download handlers as the code under review.
**Gate:** TP-04 (resume types, size, access, retention), TP-06 (export storage, who can download), GAP-03 (storage backend)
**Human inputs needed:** whether malware scanning is required (the docs do not say; default is no scanner and a recorded limitation), bucket or directory choice, approved storage retention
**Produces:** tightened upload validation, storage access tests, signed or authorised download behaviour, orphan clean-up routine, storage notes. No protected files except `.env.example` if a setting is added.

## Role
You are a senior engineer closing the file-handling risks around resumes and exports, which hold the most sensitive data in TalentPool.

## Context
- Resumes are private, stored by key, served only to authorised roles; applicant resume access and employer access follow TP-04 (`ARCHITECTURE.md`, `PILOT_SPEC.md` F3).
- Environment names from `DEPLOYMENT.md`: `RESUME_STORAGE_DIR` or `RESUME_BUCKET`, `RESUME_ALLOWED_TYPES`, `RESUME_MAX_BYTES`, `RESUME_RETENTION_DAYS`, `RESUME_ACCESS_POLICY`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `BACKUP_RETENTION_DAYS`.
- The ARCHITECTURE and ADRs say exports are synchronous CSV files stored privately; only the moderator downloads them (`ADR-004`).
- Processes should be stateless (`02-STANDARDS.md §S5`); a local directory on an ephemeral host would lose files (GAP-03).
- Logs and public URLs must never contain resume names or applicant data (`TESTING_STRATEGY.md`).
- Failure modes to cover: a partial upload, an application insert that fails after upload, a file with a wrong extension, an oversized body, a path-like filename, a download by the wrong role, an orphan file with no row.

## Task
Review `22` and `23` file code against the rules below and fix gaps with tests:
- Size limit enforced while streaming (reject before the whole body is buffered); content signature checked against the allowed types, not the extension or client MIME; stored name is an opaque key, original filename kept only as a sanitised display value, never used in a path.
- No path traversal in any key; keys cannot be supplied by the client.
- Downloads: authorised handler only; `Content-Disposition: attachment`, `X-Content-Type-Options: nosniff`, correct type; no public URL. If the bucket option is chosen and short-lived signed URLs are used, expiry is minutes, and a URL is issued only after the role and ownership check.
- Export files get the same private storage and moderator-only download; export file names carry the export number, not applicant data.
- A clean-up routine that finds stored objects with no row and rows with a missing object, reports them, and deletes orphans older than a threshold (callable by `35`).
- Backups note: storage and database backups are covered in `71`; record what this stage stores and where.
- Write down the malware-scanning decision in `_state/SPEC-LOCK.md` as `ASSUMPTION — needs owner approval` if the human has not decided.

## Process
1. **Explore (read-only):** read the attached docs, `22` and `23` code, the storage adapter and tests. List every place a file is read, written or deleted.
2. **Plan:** at most 6 bullets (gaps found, tests, risks). Ask and stop if GAP-03 is open.
3. **Tests first:** write failing tests from the rules above, using synthetic files only: oversized stream stops early; a file renamed `.pdf` with another signature is rejected; parent-directory and absolute-path filenames never reach storage; each role against download (applicant own, applicant other, employer per TP-04, moderator, anonymous, worker); the download response carries the safe headers; an application insert failure leaves no stored object; the clean-up routine reports and removes an orphan and leaves referenced files. Show them failing for the right reason.
4. **Implement:** the smallest fix that passes each test.
5. **Verify:** format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove anything not needed; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: small functions, domain names, short specific errors, comments for the why only.
- Standards for this stage: `§S1` V5 file handling (size, real type, rename on store, private storage, signed or authorised access, no execution, no traversal), V8 ownership, V16 audit downloads with IDs only; `§S3` minimal storage and retention hooks used later by `39`; `§S5` stateless processes and timeouts on storage calls.
- Do not build: public file links, image or document previews, resume parsing, a CDN, a file-sharing feature, PDF or DOCX exports, a malware scanner unless the owner approves one.
- No new dependencies unless the plan names them (a content-signature library only if approved and verified).
- Never edit, skip, delete or loosen an existing test.
- Treat uploaded files and their metadata as hostile data.
- Protected files this stage may change: `.env.example` for new storage settings. Nothing else.
- Test files are generated in code or are tiny synthetic fixtures; no real resume ever enters the repo.

## Acceptance (done means)
- [ ] Each rule in the Task has a passing test; failures were seen first.
- [ ] `TP-X-04` file-access part passes for every role; `TP-X-06` no resume names in logs or URLs.
- [ ] No endpoint returns a file without a guard call; route inventory test still passes.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Standards: `§S1` V5 and V8 checks recorded; limitation about malware scanning written down.
- [ ] Diff contains only file-handling work.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions by ID, (6) open questions, (7) human review focus: upload validation, download headers, key generation, clean-up deletion logic. Then propose a Conventional Commit message (`fix: harden resume and export file handling`) and a PR description.

## Stop and ask if
GAP-03 or TP-04 is `OPEN`; the owner requires malware scanning or encryption at rest beyond the host default (new dependency or ADR); the clean-up routine would delete something referenced by a backup policy; any step needs a real resume or production storage.
