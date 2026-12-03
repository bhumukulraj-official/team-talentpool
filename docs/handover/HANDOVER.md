# Handover — TalentPool

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹28,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for moderated jobs, filters, applications/external clicks and export |
| Live/staging application | Not deployed | HTTPS URL, moderator/employer/applicant access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private resume/application export | Not configured | Resume/export access policy, retention and role-scoped download evidence |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no ATS/scraper/ranking provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named board operator/privacy owner signatory and approval date |

## Product-specific artifacts to verify

- Employer verification and moderated job form with rejection/republish rules.
- Job fields/apply mode/expiry/time zone/expired visibility and location/skill normalization/filter semantics/empty/tie behavior.
- Consented applications with private resume access/type/size/retention and employer/applicant permissions.
- External apply URL allowlist, click measurement and consent/notice.
- Application export with approved fields, formula escaping and export audit; no ATS/scraper/resume ranking/paid subscription claim.
- Permission evidence: employer/applicant/moderator/worker cannot access unauthorized jobs, resumes, applications or exports.

## Open integration/compliance gates

- TP-01: employer verification, moderation roles and rejection/republish rules — Client board operator — **Open — blocker**.
- TP-02: job fields, apply mode, expiry/time zone and expired visibility — Client board operator — **Open — blocker**.
- TP-03: location/skill normalization, filter semantics and empty/tie behavior — Client board operator — **Open — blocker**.
- TP-04: resume access/type/size/retention and employer/applicant permissions — Client board operator + privacy owner — **Open — blocker**.
- TP-05: external apply URL allowlist, click measurement and consent/notice — Client board operator + Studio lead — **Open — blocker**.
- TP-06: application export fields, formula escaping and representative fixtures/acceptance signatory — Client owner — **Open — blocker**.
- TP-07: tax, revisions, warranty/support/cancellation and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, moderation/job/filter/export rule versions, synthetic fixtures, resume/export samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies moderation, filters, applications, external clicks, export and restore. Confirm employer/job/application/resume/click/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, moderation/job/filter/export versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed TalentPool moderated-job/application pilot for one board**. Do not call it built, ATS-synced or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed job/applicant/resume data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm moderation/job/filter/resume/external-apply/export rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
