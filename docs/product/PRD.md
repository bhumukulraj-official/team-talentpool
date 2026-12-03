# Product requirements — TalentPool

Status: proposed for client confirmation. Budget envelope: ₹28,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need and payer

Niche job-board operators collect roles through forms and applications in spreadsheets, with inconsistent moderation and expiry. The buyer is one niche job-board operator; the buyer pays the studio **₹28,000** and pays hosting/storage directly. Today the operator reviews employer submissions manually, publishes listings, filters candidates in a spreadsheet and exports applications. The job is to publish jobs through a moderated admin form, filter by location/skills, collect consented applications or external apply clicks, expire listings and export applications. The buyer can show a moderated niche board and a consent-aware applicant pipeline.

## Users and intended result

- **Moderator/admin:** verifies employers, creates/moderates/publishes/expires jobs, manages filters, views applications and exports under policy.
- **Employer:** submits/edits own job drafts and views own listing status; cannot publish without moderation or access other employers' jobs/applicants.
- **Applicant:** browses/filters published jobs, submits a consented application or uses an external apply link and views own submission status.
- **Worker/service:** computes filters/expiry and export files; cannot moderate jobs, change data or export without admin action.
- **Anonymous/public:** may view published, unexpired jobs and use approved external apply; no application/admin access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Publish niche jobs through a verified-employer, moderated admin form with history.
2. **F2:** Filter published/unexpired jobs by approved location and skill semantics deterministically.
3. **F3:** Collect consented applications with private resume access or record allowlisted external apply clicks without claiming external completion.
4. **F4:** Expire listings to stop new applications/clicks and export approved application fields with idempotent export IDs.

## Main user journey

An employer submits a job and the moderator verifies/publishes it. Applicants filter published jobs and submit a consented application or use an approved external apply link. Expiry stops new applications/clicks. The moderator reviews and exports approved application data. No ATS automation, resume ranking or scraped aggregation occurs.

Domain lifecycle proposal: job `draft → moderated → published → expired`; application `submitted → reviewed → closed`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove employer verification/moderation, filter semantics, draft/expired exclusion, consent/resume access, external-click idempotency and expiry enforcement.
- Prove applicants cannot see others, employers cannot self-publish/access other employers and anonymous/employer cannot export.
- No ATS automation, paid employer subscriptions, resume ranking or scraped job aggregation claim. Agree numeric targets using representative jobs/applicants before acceptance.

## Dependencies and launch constraints

- The client supplies employer verification/moderation, job fields/expiry, filter semantics, resume access/retention, external-apply measurement and export fields (`PILOT_SPEC.md` §3).
- One niche board, one moderator/admin, approved employers, one job schema, one application/export template and one production environment.
- No ATS automation, paid employer subscriptions, resume ranking or scraped job aggregation.

## Non-functional baseline

Use HTTPS, server-side secrets, least-privileged moderator/employer/applicant access, private resume storage, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable job/application screens. Baseline workload is one niche board, not an ATS or aggregator. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. TP-01 through TP-06 are unresolved build/acceptance blockers; TP-07 is a commercial gate.
