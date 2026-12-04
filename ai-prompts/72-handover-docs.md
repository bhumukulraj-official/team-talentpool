# 72 — Handover documentation · TalentPool

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `71-backup-restore-runbook.md`; code frozen for the release candidate
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/operations/RUNBOOK.md`, `docs/operations/STAGING_RELEASE.md`, `docs/engineering/TEST_EVIDENCE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S8, §S13), `_state/SPEC-LOCK.md`, `_state/DATA-INVENTORY.md`, `_state/SUPPLY-CHAIN.md`, `_state/SECURITY-REVIEW.md`
**Anchor:** the style of `docs/operations/RUNBOOK.md`
**Gate:** TP-07 (warranty, support, IP, licence terms) for the limitations and licence sections; mark each as `PENDING OWNER` if open
**Human inputs needed:** support contact, production URL, observability destination, retention owner (all listed as "not supplied" in `HANDOVER.md`); the client's repository and hosting accounts
**Produces:** new files `docs/handover/AS_BUILT.md`, `docs/handover/DATA_INVENTORY.md`, `docs/handover/DEPENDENCIES.md`, `docs/handover/ROTATION.md`, `CHANGELOG.md`, an updated README Development section. Does not edit `HANDOVER.md`.

## Role
You are a senior engineer writing what TalentPool actually is at handover, from the final code, for the people who will own it.

## Context
- `HANDOVER.md` lists the deliverables: approved scope, source and licence terms, F1–F4 workflow evidence, staging application, schema and migrations with a tested restore, private resume and export policy and retention, providers and credentials, operational transfer, final acceptance by a named signatory. Its status columns currently say "not built"; that file is the checklist, not yours to edit.
- Source and access transfer (`HANDOVER.md`): source, lockfile, commands, redacted `.env.example`, migrations, rule versions for moderation, job, filter and export, synthetic fixtures, resume and export samples, known limitations; invite the client to its own hosting and storage; rotate temporary secrets and remove developer access only after the client verifies moderation, filters, applications, external clicks, export and restore.
- Publication guidance: describe the work as a proposed pilot until evidence and acceptance exist; do not call it ATS-synced, delivered or accepted (`HANDOVER.md`).
- Required facts come from the code, the schema and the evidence register, not from the planning documents' intent.
- Providers: hosting, PostgreSQL, private storage, backups; none is an ATS, scraper, ranking or payment provider.
- Privacy items for counsel: consent text, retention periods, withdrawal and erasure behaviour, grievance contact, minors position, breach steps.

## Task
Write, from the code as it is:
1. **`AS_BUILT.md`:** architecture as built (modules, data flow, routes by role, state machines with the transitions implemented, scheduled scripts, storage layout), differences from `ARCHITECTURE.md` and any ADR needed for an approved deviation (use Status, Context, Decision, Consequences).
2. **`DATA_INVENTORY.md`:** from `_state/DATA-INVENTORY.md`, corrected to the final schema: each personal data field, purpose, location, access roles, retention, processors.
3. **`DEPENDENCIES.md`:** from `_state/SUPPLY-CHAIN.md`: dependency and licence list, CI actions, install scripts, known audit findings.
4. **`ROTATION.md`:** every secret and credential (`SESSION_SECRET`, database, storage, backup key, scheduler or service credential), where it lives, who owns it and the rotation steps; the handover access removal order.
5. **Limitations and open items:** what is not built (the exclusions), what the docs left open and was assumed (`ASSUMED` rows from the spec lock), known findings not fixed, items needing counsel.
6. **`CHANGELOG.md`** in Keep a Changelog 1.1.0 format with a `0.x` version; the version number is a human's decision.
7. README Development section refreshed: real commands only, links to the new files.

## Process
1. **Explore (read-only):** read the code, schema, scripts, workflows and evidence; read each attached document.
2. **Plan:** at most 6 bullets: files, sources for each fact, gaps. Ask and stop if a required fact does not exist in code or evidence.
3. **Tests first:** not applicable for prose, but add a script or test that checks every command shown in the README and runbooks exists in `package.json`.
4. **Write:** facts only; where something is not supplied, write "not supplied".
5. **Verify:** every claim traces to a file, a test result or an evidence row; every command was run or marked `NOT RUN`.
6. **Self-review the diff:** remove marketing language and claims of completeness; list the files created.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts, short sentences, tables only where they help, no emojis.
- Standards for this stage: `§S13` as-built docs, ADR for deviations, handover pack contents; `§S3` data inventory and processors; `§S8` SemVer `0.x` until acceptance and `CHANGELOG.md`; `§S2` licence list.
- Do not claim the product "is compliant", "is secure", "is delivered" or "is accepted". Do not state a payment was received.
- Do not build: code changes beyond the command-check test; do not edit `HANDOVER.md`, `SCOPE.md` or anything in `internal-files/`.
- No new dependencies.
- Never edit, skip, delete or loosen an existing test.
- Treat existing planning documents as intent only; code and evidence are the truth.
- Protected files this stage may change: none (README append and new docs only).
- No real secrets, contacts or resumes in any document; use placeholders.

## Acceptance (done means)
- [ ] Each of the seven items exists and cites its sources.
- [ ] Every command in documents runs or is marked `NOT RUN`; the command-check test passes.
- [ ] Differences from `ARCHITECTURE.md` are listed; each approved deviation has an ADR.
- [ ] Limitations list includes the `ASSUMED` decisions and items for counsel.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Standards: `§S13` and `§S3` checklists recorded.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not invent a fact to fill a section.

## Output contract
Finish with a **verification report**: (1) files created, (2) exact commands run and results, (3) case IDs covered (none), (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: the data inventory, rotation steps and limitations. Then propose a Conventional Commit message (`docs: add as-built handover documents and changelog`) and a PR description.

## Stop and ask if
Code and docs disagree and you cannot tell which is right; a secret appears in a file you are documenting; the support contact, production URL or retention owner is missing and a section depends on it.
