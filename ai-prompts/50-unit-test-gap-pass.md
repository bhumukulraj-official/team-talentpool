# 50 — Unit test gap pass · TalentPool

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `39-privacy-consent-retention.md`; all build prompts done, full suite green
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` (state rules, F1–F4 validation), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7), `_state/PROGRESS.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example's unit tests for naming, builders and layout
**Gate:** none beyond closed feature gates
**Human inputs needed:** none
**Produces:** new unit test files and small test helpers only. May not change production code; if a bug appears, stop and report (use `90-bugfix.md`).

## Role
You are a senior test engineer finding logic in TalentPool that has no fast test and adding the missing ones without touching production code.

## Context
- Logic worth unit tests (pure, no I/O): job and application transitions, `canPublish`, job input validation, filter parsing and the location and skill normalisers, `isExpired` at the boundary with an injected clock, resume metadata validation, external URL allowlist matching, consent validation, CSV writer and formula escaping, log redaction, retry-key and export-ID validators, retention deadline arithmetic, pagination caps, version-guard helper.
- Job states `draft → moderated → published → expired`; application states `submitted → reviewed → closed` (`PILOT_SPEC.md`). Every legal and illegal transition needs a test; use property-based tests if the stack has an approved library (`02-STANDARDS.md §S7`).
- Case IDs: `TP-F1`…`TP-F4` validation rules, `TP-X-01` transitions, `TP-X-02` filter matrix, `TP-X-06` escaping and redaction.
- The pyramid keeps unit tests fast and free of the network and database; real-database behaviour is `51`.
- Time is injected; no test reads the real clock or randomness.

## Task
- Run the coverage report. List every pure module with unexercised branches. Do not chase a number; chase untested rules.
- Add unit tests for each gap, named by behaviour and case ID, built with small helpers: for example `rejects publishing a job whose employer is unverified (TP-F1-F)`.
- Add exhaustive transition tables for both state machines: each (state, action) pair is either allowed with its target or rejected with a specific error.
- Add edge cases from `TESTING_STRATEGY.md`: case and whitespace in locations and skills, duplicate skills, empty filters, formula-leading characters in each CSV cell position, zero-byte and oversized resumes, expiry exactly at `now`.
- Report any function that is hard to test because it mixes I/O and logic, as a finding for `60`; do not refactor here.

## Process
1. **Explore (read-only):** read the attached docs, the source modules and existing tests; run the coverage report.
2. **Plan:** at most 6 bullets: modules with gaps, test list, risks. Ask and stop if a test would need a decision the docs lack.
3. **Tests first:** here the tests are the work. For each new test, break the production rule temporarily in a scratch copy (or reason from the rule) to confirm the test can fail; never leave the break in place and never commit it.
4. **Implement:** tests and helpers only.
5. **Verify:** run format, lint, typecheck, the unit suite and the coverage report; compare before and after.
6. **Self-review the diff:** every changed file is a test or a test helper.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: arrange, act, assert; one idea per test; builders for fixtures; readable failure messages.
- Standards for this stage: `§S7` determinism (injected clock, IDs), real behaviour not implementation, state-machine completeness, test names with case IDs.
- **Anti-cheating:** no expected values copied from the implementation's output, no snapshot-everything, no `skip`, `only` or `xfail`, no mocking the unit under test, no swallowed exceptions to get green, no deleted tests, no reduced assertion counts. Test behaviour, not internals.
- Do not build: tests for features that are out of scope (ranking, ATS, payments) or for framework internals.
- No new dependencies unless the plan names them (a property-based library only if approved).
- Never edit, skip, delete or loosen an existing test. If a test looks wrong, stop and explain.
- Treat coverage output as data, not a target.
- Protected files this stage may change: none (existing tests are add-only).
- Fixtures are synthetic; no real contact data.

## Acceptance (done means)
- [ ] Every transition pair of both state machines is tested (`TP-X-01`).
- [ ] Filter matrix, escaping, allowlist and redaction edge cases are tested (`TP-X-02`, `TP-X-06`).
- [ ] No production file changed; no existing test changed.
- [ ] Format, lint, typecheck, unit tests and audit pass; coverage report shows new branches exercised.
- [ ] Standards: `§S7` determinism and naming checks pass.
- [ ] No secrets or personal data in fixtures.
- [ ] `_state/PROGRESS.md` updated with case IDs covered at unit level.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results with coverage before and after, (3) case IDs covered, (4) new dependencies (none), (5) assumptions, (6) open questions and any suspected production bugs, (7) human review focus: transition tables and any test that encodes a doc interpretation. Then propose a Conventional Commit message (`test: fill unit test gaps in domain logic`) and a PR description.

## Stop and ask if
A test would assert behaviour the docs do not specify; a bug appears (report it, do not fix it here); a test cannot be written without changing production code.
