# Progress — TalentPool

Updated by the build agents at the end of each stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case results: `NOT RUN`, `PASS`, `FAIL`. A case is `PASS` only with a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Stage | Status | Notes |
|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | |
| 11-plan | Start | NOT STARTED | |
| 12-scaffold | Start | NOT STARTED | |
| 13-ci-guardrails | Start | NOT STARTED | |
| 14-data-model | Start | NOT STARTED | |
| 15-auth-permissions | Start | NOT STARTED | |
| 16-cross-cutting-foundations | Start | NOT STARTED | |
| 20-feature-F1 | Build | NOT STARTED | golden example path: (fill after) |
| 21-feature-F2 | Build | NOT STARTED | |
| 22-feature-F3 | Build | NOT STARTED | |
| 23-feature-F4 | Build | NOT STARTED | |
| 33-files-and-storage | Build | NOT STARTED | |
| 35-background-work | Build | NOT STARTED | |
| 38-ui-states-and-a11y | Build | NOT STARTED | |
| 39-privacy-consent-retention | Build | NOT STARTED | |
| 50-unit-test-gap-pass | Test | NOT STARTED | |
| 51-integration-tests | Test | NOT STARTED | |
| 52-e2e-acceptance | Test | NOT STARTED | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | |
| 55-test-evidence-register | Test | NOT STARTED | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | |
| 57-performance-smoke | Test | NOT STARTED | |
| 60-self-review-and-human-pass | Review | NOT STARTED | |
| 61-security-review | Review | NOT STARTED | |
| 62-independent-review | Review | NOT STARTED | |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | |
| 70-deployment-staging | Ship | NOT STARTED | |
| 71-backup-restore-runbook | Ship | NOT STARTED | |
| 72-handover-docs | Ship | NOT STARTED | |
| 73-release-gate-audit | Ship | NOT STARTED | |
| 90-bugfix, 91-change-request, 92-resume-context, 93-dependency-update | Utility | NOT STARTED | run when needed |

Skipped by design: `30-integration-*`, `32-payments`, `34-llm-features`, `36-realtime-or-live-updates` (see `00-PLAYBOOK.md` section 8).

## Acceptance cases

`TP-F*` IDs come from `docs/engineering/TESTING_STRATEGY.md`. `TP-X-*` IDs are derived: 01–07 from that file's check lists, 08–12 from `02-STANDARDS.md`.

| Case | Meaning | Owning prompt(s) | Level | Status |
|---|---|---|---|---|
| TP-F1-P | Verified employer submits a valid job; moderator publishes it with history | 20 | unit, integration, e2e | NOT RUN |
| TP-F1-F | Unverified employer, invalid fields or expiry, stale moderation leave job unpublished; no self-publish; no cross-employer edit; drafts hidden | 20, 15 | unit, integration | NOT RUN |
| TP-F2-P | Filters return the expected published, unexpired jobs | 21 | unit, integration, e2e | NOT RUN |
| TP-F2-F | Invalid filters leave the prior list; drafts and expired absent; no ranking; cross-board denied | 21 | unit, integration | NOT RUN |
| TP-F3-P | Consented application stores approved fields and resume; external click records once and redirects to the allowlisted URL | 22 | integration, e2e | NOT RUN |
| TP-F3-F | Expired, no consent, invalid resume or URL create nothing; retry does not duplicate; others' applications unreadable; click not called an application | 22 | unit, integration | NOT RUN |
| TP-F4-P | Expiry stops new applications and clicks; admin exports approved fields with formula escaping | 23, 35 | unit, integration, e2e | NOT RUN |
| TP-F4-F | Expired jobs remain; empty export is a true empty state; failed export retryable and harmless; only moderator exports; cross-board denied | 23 | integration | NOT RUN |
| TP-X-01 | Every legal and illegal job and application transition | 20, 22, 23, 50 | unit, integration | NOT RUN |
| TP-X-02 | Filter matrix: normalisation, case, whitespace, multiple skills, empty, expired and draft exclusion | 21, 50 | unit | NOT RUN |
| TP-X-03 | Replay of applications, clicks and exports creates no duplicate | 22, 23, 54 | integration | NOT RUN |
| TP-X-04 | Resume access after role change; retention and deletion | 22, 33, 39, 53 | integration | NOT RUN |
| TP-X-05 | Visibility matrix: public, applicant, employer, moderator, worker | 15, 51, 53 | integration | NOT RUN |
| TP-X-06 | Resumes, contacts, consent absent from logs and URLs; formula escaping | 16, 23, 53 | unit, integration | NOT RUN |
| TP-X-07 | Staging smoke, restore drill, representative journey | 70, 71, 55 | manual, e2e | NOT RUN |
| TP-X-08 | Stale version and double submit | 16, 20, 54 | integration | NOT RUN |
| TP-X-09 | Accessibility: axe run, keyboard pass, 320 px and 200% zoom | 38, 56 | tool, manual | NOT RUN |
| TP-X-10 | Performance smoke: plans, load, web vitals | 57 | measurement | NOT RUN |
| TP-X-11 | Consent withdrawal, erasure, retention hooks | 39, 35 | integration | NOT RUN |
| TP-X-12 | Session, CSRF, rate limits, security headers | 15, 16, 53 | integration | NOT RUN |

## Decisions and deviations

Record each approved deviation from the docs, with decision ID, date, approver and the ADR path if one was written. Record assumptions closed or changed after `10`.

- (none yet)
