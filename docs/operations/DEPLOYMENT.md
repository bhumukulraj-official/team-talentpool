# Deployment, integrations and operations — TalentPool

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, private resume/export storage or production URL exists yet. Runtime: one Next.js full-stack application with private resume storage and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private resume/application-export storage.
- Client board operator/privacy owner supplies employer verification/moderation roles/rejection/republish rules (TP-01), job fields/apply mode/expiry/time zone/expired visibility (TP-02), location/skill normalization/filter semantics/empty/tie behavior (TP-03), resume access/type/size/retention/employer/applicant permissions (TP-04), external apply URL allowlist/click measurement/consent/notice (TP-05), application export fields/formula escaping, representative fixtures and acceptance signatory.
- No ATS, scraper, resume ranking or paid employer subscription account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify employer verification/job moderation, location/skill filters, consented application/resume access, external apply allowlist/click measurement and application export with synthetic jobs/applicants. Confirm no ATS sync, scraping, resume ranking or paid subscription occurs. Any future ATS/job-board/payment integration needs a new ADR, integration contract, privacy review and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production boards, databases and resume/export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and moderator/employer/applicant sessions.
- `EMPLOYER_VERIFICATION_RULE`, `MODERATION_ROLES`, `JOB_REJECTION_REPUBLISH_RULE` — employer/job moderation.
- `JOB_REQUIRED_FIELDS`, `APPLY_MODE`, `JOB_EXPIRY_RULE`, `JOB_TIME_ZONE`, `EXPIRED_VISIBILITY_RULE` — job lifecycle.
- `LOCATION_NORMALIZATION`, `SKILL_NORMALIZATION`, `FILTER_SEMANTICS`, `FILTER_EMPTY_TIE_RULE` — search/filter behavior.
- `RESUME_STORAGE_DIR` or `RESUME_BUCKET`, `RESUME_ALLOWED_TYPES`, `RESUME_MAX_BYTES`, `RESUME_RETENTION_DAYS`, `RESUME_ACCESS_POLICY` — private resumes.
- `EXTERNAL_APPLY_ALLOWLIST`, `EXTERNAL_CLICK_MEASUREMENT`, `APPLICANT_CONSENT_TEXT` — external apply controls.
- `APPLICATION_EXPORT_FIELDS`, `CSV_FORMULA_ESCAPE=true`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private export, retention and sanitized logging.

Never commit real resumes/applicant contact data, employer credentials, external apply tokens or session secrets. Use synthetic jobs/applicants until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private resume/export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: unverified employer/rejected job, expired job visibility, filter normalization/empty ties, unauthorized resume access and disallowed external URL/failed export.
4. Verify moderated job form, location/skill filters, consented application/private resume access, external apply allowlist/click measurement/expiry and application export. Confirm no ATS/scraper/ranking/paid subscription call and employer/applicant cannot access unauthorized data.
5. Deploy production only after client approval. Record version, migration, moderation/job/filter/export versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client board operator/privacy owner owns resume/application retention and the client technical contact owns database/resume/export backups. Proposed baseline until TP-04/TP-06 close: daily encrypted PostgreSQL and private-resume/export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Employer/job/application/resume/click/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe moderation/job expiry errors, filter anomalies, resume access/storage growth, external click failures, export failures, database health and backup age. Alert through one client-approved channel without applicant/resume payloads or secrets. No external ATS/job-board provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect moderation/job/filter:** unpublish affected jobs or pause applications, preserve moderation/job/filter versions, obtain operator correction and identify affected employers/applicants.
- **Resume/applicant exposure:** revoke affected sessions/resume/export access, stop public sharing, preserve sanitized evidence and notify the board operator/privacy owner under the approved response process.
- **Unsafe external apply URL:** disable the link, preserve allowlist/click evidence, obtain operator review and verify the destination before re-enabling.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
