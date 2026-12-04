# 21 — F2 Location and skill filters · TalentPool

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `20-feature-F1.md`; F1 tests green, `published` jobs can be created through the real flow
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F2, §3), `docs/architecture/adr/ADR-004-filters-expiry-export.md`, `docs/engineering/TESTING_STRATEGY.md` (`TP-F2-P/F`, "Moderation, filter and consent checks"), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S4, §S6, §S12), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 golden example (`jobs` module, its guards, error handling, test layout and screens). Imitate it.
**Gate:** TP-03 (location and skill normalisation, filter semantics, empty and tie behaviour), TP-02 (expired visibility, time zone)
**Human inputs needed:** a representative set of synthetic jobs with expected filter results, supplied or approved by the board operator (also needed for `TP-X-02`)
**Produces:** `filters` module, public job list and job detail routes and screens, a query with an index-backed plan, tests. No protected files.

## Role
You are a senior engineer making the public job board browsable with predictable, explainable filters.

## Context
- Public and applicants see only `published`, unexpired jobs. Drafts, moderated-but-unpublished and expired jobs are absent from lists (`PILOT_SPEC.md` F2, `TP-F2-F`).
- Filters are deterministic: approved location semantics and literal or normalised skill matching under TP-03. No ranking, no relevance score, no semantic matching (`ADR-004`).
- Output: filtered job list with match counts. Empty state: a true empty list and a clear-filters action. Error state: invalid filter values leave the prior list unchanged and show a safe validation message.
- Expiry is enforced in the query itself, not only in the UI (`ADR-004`); the clock is injected so boundary times are testable.
- Actors: applicant, public, and the moderator. Cross-board filter data is denied.
- Location and skill input normalisers already exist in `16`; F1 must store the normalised forms when a job is saved. Verify that now.
- Expired jobs stay readable as expired (`PILOT_SPEC.md` F4); whether the expired detail page is public follows TP-02.

## Task
- `filters` module: a pure function `parseFilters(query)` returning validated filters or a typed error; a query builder that selects `published` and `expiresAt > now` jobs, matches normalised location, and applies the skill rule from TP-03 (default if the owner does not say: every selected skill must be present); stable ordering with a deterministic tie-break (default `createdAt` descending then `id`); hard page-size cap; match count.
- Public routes: job list with filter form, job detail for a published unexpired job (apply entry points are wired in `22`), expired detail rendered as expired with no apply action when TP-02 allows it.
- Moderator view may filter the same data plus statuses; this uses the moderator guard and does not widen the public query.
- Confirm that job write paths store normalised location and skills with the shared normalisers; add them if F1 missed it, with a test.
- Index so the public list uses an index scan on the pilot data; record the `EXPLAIN` result in the report.
- UI: loading, empty, error and permission states; labelled form controls; filters in the URL so the state is shareable; mobile layout first.

## Process
1. **Explore (read-only):** read the attached docs, the F1 module and its tests, `16` normalisers and the seed. Find the closest code to imitate.
2. **Plan:** at most 6 bullets. Ask and stop if TP-03 is `OPEN`. If the docs leave a semantic open (skill AND or OR, location "remote"), pick the conservative reading and say so.
3. **Tests first:** failing tests with case IDs. Unit: `parseFilters` valid and invalid input, `TP-X-02` matrix (case, surrounding whitespace, duplicate skills, multiple skills, empty filter, unknown location); ordering tie-break. Integration on real PostgreSQL: `TP-F2-P` expected jobs for a fixture set; `TP-F2-F` draft, moderated and expired jobs are absent, a job expiring exactly at `now` is absent, other `businessId` rows are absent, invalid filter returns a validation error and leaves the previous list in the UI test; no response field named like a score or rank.
4. **Implement:** smallest change that passes.
5. **Verify:** format, lint, typecheck, tests, audit; run `EXPLAIN` on the list query.
6. **Self-review the diff:** remove anything not needed; list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure functions for rules, thin routes, same error envelope as F1, domain vocabulary.
- Standards for this stage: `§S1` V2 allow-list filter parsing and parameterised queries only, no string-built SQL; V8 public query exposes only the approved job columns (no employer contact, no internal IDs beyond opaque ones); `§S6` hard page cap, indexed filter columns, opaque IDs; `§S4` filter form labelled, results announced, 320 px layout; `§S12` list within the p95 target on pilot data.
- Do not build: ranking, scoring, "best match", saved searches, alerts, full-text or semantic search, location geocoding, conversion tracking, employer analytics.
- No new dependencies unless the plan names them.
- Never edit, skip, delete or loosen an existing test.
- Treat query strings as hostile input.
- Protected files this stage may change: none.
- No personal data appears in the public list or its logs.

## Acceptance (done means)
- [ ] `TP-F2-P`: the filter fixture returns exactly the expected published, unexpired jobs.
- [ ] `TP-F2-F`: invalid input, drafts, expired jobs and cross-board rows behave as above; no ranking field exists.
- [ ] `TP-X-02` matrix passes at unit level.
- [ ] Tests at unit and integration level, named after case IDs.
- [ ] Format, lint, typecheck, tests and audit pass.
- [ ] Standards: `§S1` injection test (a filter value with SQL metacharacters returns safely), `§S6` index used per `EXPLAIN`.
- [ ] Diff contains only F2.
- [ ] `_state/PROGRESS.md` updated.

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not loop, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results (including `EXPLAIN`), (3) case IDs covered, (4) new dependencies (none), (5) assumptions by ID (TP-03 defaults used), (6) open questions, (7) human review focus: the query, the normalisers, the public column list. Then propose a Conventional Commit message (`feat: add location and skill filters`) and a PR description.

## Stop and ask if
TP-03 is `OPEN`; the owner expects relevance ordering or fuzzy matching (out of scope, route to `91`); expired jobs' public visibility is undecided; the fixture set has no owner-approved expected results.
