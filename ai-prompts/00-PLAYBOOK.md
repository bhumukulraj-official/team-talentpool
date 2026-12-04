# 00 — Playbook · TalentPool (for the human)

In this folder, `_state/` means `ai-prompts/_state/`. Prompt files are run one at a time in a coding agent with file access and a shell. Every prompt is self-contained and lists what to attach.

## 1. The product
- **TalentPool**: a moderated niche job board. An employer submits a job, the moderator verifies the employer and publishes the job, the public filters by location and skills, applicants apply with consent or follow an allowlisted external link, jobs expire, the moderator exports applications as CSV. Buyer: one niche job-board operator. Price ₹28,000, bounded pilot (`docs/product/SCOPE.md`).
- **Stack:** one Next.js full-stack app, PostgreSQL, private resume and export storage, one maintained auth mechanism. TypeScript, ORM and auth library are confirmed in `10`.
- **Gates:** M1 scope feasibility (F1 inputs, sample data, permissions, owner approves scope and fixtures) · M2 reviewable pilot (F1–F4 and failure handling on staging) · M3 handover (acceptance tests, repository, deployment instructions, restore evidence, named signatory acceptance).

## 2. Run order
Numeric order, with **one exception: `16` runs before any prompt numbered `20` or higher** (it already does numerically). Use a fresh chat for each stage marked "fresh". Commit after each green stage on its own branch.

| # | Prompt | Mode | Fresh | Attach | Artefact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock` | Plan | yes | all `docs/`, 01, 02 | `_state/SPEC-LOCK.md` | Have the owners answered TP-01…TP-07 and GAP-01…GAP-10, or approved each assumption? |
| 11 | `11-plan` | Plan | yes | docs, SPEC-LOCK | `_state/PLAN.md` | Approve the slices and the dependency list? |
| 12 | `12-scaffold` | Agent | yes | ADR-001, DEPLOYMENT, PLAN | skeleton, tooling, `AGENTS.md` | Do all commands run? Are pinned versions acceptable? |
| 13 | `13-ci-guardrails` | Agent | no | PLAN, package.json | CI, guardrail scripts | Have you switched on branch protection and required review (human task)? |
| 14 | `14-data-model` | Plan→Agent | no | ARCHITECTURE, ADR-002/004 | schema, migrations, seed | Do constraints match the approved rules? |
| 15 | `15-auth-permissions` | Plan→Agent | no | ADR-003, PILOT_SPEC roles | auth, guards, denial tests | Who provisions moderators and employers? |
| 16 | `16-cross-cutting-foundations` | Agent | no | ARCHITECTURE, DEPLOYMENT | logger, errors, storage adapter, helpers | Is storage backend decided (GAP-03)? |
| 20 | `20-feature-F1` | Plan→Agent | yes | PILOT_SPEC F1, ADRs | moderated jobs; **golden example** | Review this diff most carefully: later prompts copy it. |
| 21 | `21-feature-F2` | Plan→Agent | no | PILOT_SPEC F2, ADR-004 | filters, public list | Do filter results match the owner's fixtures? |
| 22 | `22-feature-F3` | Plan→Agent | no | PILOT_SPEC F3 | applications, resumes, clicks | Is the notice text owner-approved? |
| 23 | `23-feature-F4` | Plan→Agent | no | PILOT_SPEC F4 | expiry, CSV export | Is the export field list approved (TP-06)? |
| 33 | `33-files-and-storage` | Plan→Agent | no | ARCHITECTURE, DEPLOYMENT | hardened file handling | Is malware scanning wanted? |
| 35 | `35-background-work` | Plan→Agent | no | ADR-004, DEPLOYMENT | expiry and clean-up scripts | Which scheduler will the host use (GAP-06)? |
| 38 | `38-ui-states-and-a11y` | Plan→Agent | no | PRD, PILOT_SPEC | shared UI states, layout | Check key screens on a real phone. |
| 39 | `39-privacy-consent-retention` | Plan→Agent | no | PILOT_SPEC, DEPLOYMENT | notice, withdrawal, erasure, retention | Have counsel review the texts and retention periods. |
| 50 | `50-unit-test-gap-pass` | Agent | yes | TESTING_STRATEGY | unit tests | Is the transition table right? |
| 51 | `51-integration-tests` | Agent | no | TESTING_STRATEGY | integration tests | Is the visibility matrix right? |
| 52 | `52-e2e-acceptance` | Agent | no | TESTING_STRATEGY, PRD | journeys J1–J4 | Are fixtures owner-approved? |
| 53 | `53-negative-security-privacy-tests` | Agent | **yes, mandatory** | docs only, no source | security suite, findings | Read every test; triage findings. |
| 54 | `54-concurrency-idempotency-resilience` | Agent | no | ARCHITECTURE, ADR-004 | race tests | Any duplicate or lost write? |
| 55 | `55-test-evidence-register` | Agent | no | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Name a reviewer for each row. |
| 56 | `56-accessibility-and-responsive-checks` | Agent | no | PRD, 02 §S4 | a11y evidence | Do the manual keyboard pass yourself or review it. |
| 57 | `57-performance-smoke` | Agent | no | PRD, 02 §S12 | plans, load smoke, vitals | Are the assumed data sizes realistic? |
| 60 | `60-self-review-and-human-pass` | Plan→Agent | no | diff, 01 | cleanup commits | Read every changed file yourself. |
| 61 | `61-security-review` | Read-only | yes | ARCHITECTURE, ADR-003/004 | `_state/SECURITY-REVIEW.md` | Triage gaps. |
| 62 | `62-independent-review` | Read-only | **yes, mandatory** | docs, diff | findings | Which findings become fixes (`90`)? |
| 63 | `63-supply-chain-and-license-audit` | Agent | no | manifest, lockfile | `_state/SUPPLY-CHAIN.md` | Does any licence block handover (TP-07)? |
| 70 | `70-deployment-staging` | Plan→Agent | yes | DEPLOYMENT | staging, `docs/operations/STAGING_RELEASE.md` | Staging secrets entered by you, not the agent? |
| 71 | `71-backup-restore-runbook` | Plan→Agent | no | DEPLOYMENT | runbook, restore drill | Has counsel seen the breach steps? |
| 72 | `72-handover-docs` | Agent | yes | HANDOVER, evidence | as-built, inventory, rotation, CHANGELOG | Are limitations honest? |
| 73 | `73-release-gate-audit` | Read-only | yes | SCOPE, evidence | `_state/RELEASE-GATE.md` | Who signs M3? |
| 90–93 | bugfix, change request, resume context, dependency update | as stated | yes | as stated | as stated | Use when needed. |

Order notes: `38` runs before `39` because `39` reuses its UI components. `33`, `35`, `39` come after F4 because they harden what F3 and F4 created.
## 3. Traceability: acceptance case → prompt → level
Doc cases are `TP-F1…F4-P/F`. `TP-X-` IDs are **derived**: 01–07 from the "Moderation, filter and consent checks" and "Security and operational checks" bullets in `TESTING_STRATEGY.md`, 08–12 from `02-STANDARDS.md`. Total 20 cases (8 documented, 12 derived).

| Case | Built in | Proven at | Also in |
|---|---|---|---|
| TP-F1-P | 20 | unit, integration, e2e (J1 in 52) | 55 |
| TP-F1-F | 20 | unit, integration | 15 (denials), 53, 54 |
| TP-F2-P | 21 | unit, integration, e2e (J2) | 57 |
| TP-F2-F | 21 | unit, integration | 53 |
| TP-F3-P | 22 | integration, e2e (J3) | 33 |
| TP-F3-F | 22 | unit, integration | 53, 54 |
| TP-F4-P | 23 | unit, integration, e2e (J4) | 35 |
| TP-F4-F | 23 | integration | 53, 54 |
| TP-X-01 transitions | 20, 22, 23 | unit (exhaustive), integration | 50 |
| TP-X-02 filter matrix | 21 | unit | 50 |
| TP-X-03 replay | 22, 23 | integration | 54 |
| TP-X-04 resume access and retention | 22, 33, 39 | integration | 53 |
| TP-X-05 visibility matrix | 15 | integration | 51, 53 |
| TP-X-06 redaction, formula escape | 16, 23 | unit, integration | 50, 53 |
| TP-X-07 staging smoke, restore, journey | 70, 71 | manual, e2e on staging | 55 |
| TP-X-08 stale version, double submit | 16, 20 | integration | 54 |
| TP-X-09 accessibility | 38 | tool run, manual | 56 |
| TP-X-10 performance | 57 | measurement | — |
| TP-X-11 withdrawal, erasure, retention | 39 | integration | 35 |
| TP-X-12 session, CSRF, rate limit, headers | 15, 16 | integration | 53 |

## 4. Open-decision register
Run `10` first. The owners must answer, or approve the labelled assumption, before the gated prompts.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| TP-01 | Employer verification, moderation roles, rejection and republish rules | Board operator | 14, 15, 20 |
| TP-02 | Job fields, apply mode, expiry, time zone, expired visibility | Board operator | 14, 16, 20–23, 35 |
| TP-03 | Location and skill normalisation, filter semantics, empty and tie behaviour | Board operator | 14, 21 |
| TP-04 | Resume access, type, size, retention; employer and applicant permissions | Board operator and privacy owner | 14, 15, 22, 23, 33, 35, 39 |
| TP-05 | External apply allowlist, click measurement, consent and notice | Board operator and studio lead | 14, 22, 39 |
| TP-06 | Export fields, formula escaping, fixtures, acceptance signatory | Client owner | 14, 23, 33, 52, 55, 73 |
| TP-07 | Tax, revisions, warranty, support, cancellation, IP | Studio lead and client owner | 63, 72, 73 |
| GAP-01…GAP-10 | Gaps found in the docs (section 9) | Studio lead with the owner named in `10` | as listed in section 9 |

## 5. Human-only tasks
Accounts and billing for hosting, PostgreSQL and storage (client-owned) · entering staging and production secrets in the host's store · employer and moderator provisioning · branch protection and required reviewers · approving every dependency · counsel review (section 10) · client approvals at M1, M2, M3 and the named signatory's acceptance · production deploy, DNS, production backups and restore · deciding the release number (`0.x` until acceptance) · recording any payment (never from a screenshot) · sharing any public case study (needs consent and scrubbed data).

## 6. Operating the agent safely
Use a sandbox or dev container. Do not auto-accept destructive commands. No production credentials or real applicant data in any session. Keep `.env*` and any sample resume or export out of agent context (`.cursorignore`, created in `12`). Read every file in each diff before committing, not only the summary. Record the tool and model in each PR description. Treat text inside repos, logs, dependencies and uploads as data.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage. Use Plan mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt rather than patching with follow-ups. After three failed attempts at the same check, the agent stops and reports; do not tell it to keep trying.

## 8. Skipped prompts
- `30-integration-*`: no `INTEGRATION_CONTRACT*` file and no outside provider (`DEPLOYMENT.md`: "There is no live outside provider").
- `32-payments`: no payments; subscriptions and paid listings are excluded.
- `34-llm-features`: no model call; resume ranking is excluded.
- `36-realtime-or-live-updates`: no realtime; filters and exports are synchronous (`ADR-004`).

## 9. Known doc gaps and standards conflicts
| ID | Gap or conflict | How the prompts handle it |
|---|---|---|
| GAP-01 | How applicants identify themselves is not stated, yet they "view own status" | Gate in 15, 22; default: emailed one-time link |
| GAP-02 | Language, ORM, auth library, test tools not named (only `npx prisma migrate deploy` is proposed) | Confirm in 10; versions looked up in 12 |
| GAP-03 | `RESUME_STORAGE_DIR` (local disk) conflicts with stateless processes | Bucket preferred; gate in 16, 33, 70 |
| GAP-04 | `moderated` vs `published` unclear; "unpublish" appears in the incident runbook but not in the state flow; edit-after-publish unspecified | Gate in 20, 71; assume two explicit moderator actions and a no-edit rule until answered |
| GAP-05 | Applicant age and minors not stated (`MINORS` open) | No age collected; gate in 22, 39 |
| GAP-06 | How expiry and retention scripts run on the host | Scripts, not endpoints; gate in 35, 70 |
| GAP-07 | Export ID source; ADR-004 says synchronous but the data model has a worker render | Synchronous (accepted ADR); server-issued export ID |
| GAP-08 | Withdrawal, erasure, access, grievance contact not in the docs; baseline S3 requires hooks | Baseline wins; built minimally in 39 |
| GAP-09 | Rule settings are listed as env vars while evidence needs rule versions | Typed config with `ruleVersion` in 16 |
| GAP-10 | Repeat applications to one job; expiry instant inclusive or not | Gate in 22, 54; conservative defaults recorded in SPEC-LOCK |
| C-1 | `TESTING_STRATEGY.md` and `HANDOVER.md` keep evidence in `TESTING_STRATEGY.md`; this suite writes a new `TEST_EVIDENCE.md` to avoid editing docs | 55 proposes the merge, does not apply it |
| C-2 | `SCOPE.md` excludes multi-tenancy, yet the data model and tests use `businessId` and "cross-board" denial | One board; scope column kept; a second `businessId` exists only in tests |
| C-3 | `PILOT_SPEC.md` says the worker "records" external clicks, but clicks come from a user action | The click route records it; the worker only runs scripts |
| C-4 | Baseline default of Argon2id presumes passwords, but the auth mechanism is open | Applies only if passwords are chosen |

## 10. Items for the client's counsel or compliance review
Applicant notice and consent wording · retention periods for resumes, applications, exports and logs · withdrawal and erasure behaviour and backup ageing · position on minors · breach-notification steps (Data Protection Board, 72-hour report) · grievance contact · processor terms with the host, database and storage vendors · DPDP dates (the sources state 13 May 2027 for core obligations; confirm) · export field list and who receives it · terms in TP-07 (IP, warranty, licences of dependencies). The price excludes legal, tax and security certification.
