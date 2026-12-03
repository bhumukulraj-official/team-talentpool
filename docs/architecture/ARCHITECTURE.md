# Architecture — TalentPool

Status: proposed minimal design for the ₹28,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Decision records are in `adr/`.

## Deployment shape and modules

**One Next.js full-stack application with private resume storage.** Modules: moderator/employer/applicant identity → employer verification/job moderation → public job list/location/skill filters → consented application/external apply click → expiry → application export → audit. Every mutation passes server-side validation and board/role/ownership authorization. No ATS, scraper, resume ranking or paid employer subscription module exists.

Data flow: employer job draft → moderator publish → public filter → consented application or allowlisted external click → review/close → approved export. Expiry is enforced at read and apply time. Filters/exports are synchronous and idempotent. No external ATS or job aggregation call occurs.

## Conceptual data model and access

- `Employer(id,businessId,name,verificationStatus,verifiedBy)` — Moderator read/write/verify; Employer read/update own; Public read approved name only.
- `Job(id,businessId,employerId,title,description,location,skills,employmentType,applyMode,externalApplyUrl,expiresAt,status,version)` — Moderator read/write/publish/expire; Employer read/create/edit own draft; Applicant/Public read published/unexpired; Worker read.
- `ModerationEvent(id,jobId,actor,action,reason,createdAt)` — Moderator read; Employer read own outcome; service append.
- `Application(id,jobId,applicantId,contact,resumeKey,consent,status,retryKey,submittedAt)` — Moderator read/review/export; Applicant read/create own; Employer read own job under TP-04; Worker read. Unique retry key.
- `ExternalApplyClick(id,jobId,clickId,consent,clickedAt)` — Moderator read; Public create under approved rule; Worker create. Unique click/retry key.
- `ExportBatch(id,businessId,filterVersion,exportNumber,status,fileKey,createdBy,createdAt)` — Moderator read/create; Worker render. Unique export ID/number.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Moderator read; service append. Redact applicant/resume/contact data.

All entities carry stable IDs, business scope and created/updated timestamps. Jobs retain moderation/expiry history. Resumes are private. Applications/clicks retain consent and retry keys. Exact constraints/retention are implemented after TP-01 to TP-06 close.

## State flow and invariants

Job: `draft → moderated → published → expired`; application: `submitted → reviewed → closed`

- Employer/admin draft creates `draft`; moderator approval: `draft → moderated → published`; rejection returns to `draft` with reason and no public visibility.
- Expiry time passes: `published → expired`; expired jobs remain readable as expired but reject new applications/external apply clicks.
- Application submission creates `submitted`; moderator/employer review under TP-04 moves `submitted → reviewed`; close moves `reviewed → closed` with reason. No resume ranking occurs.
- External apply click is recorded once per approved retry key and redirects to the approved URL; it is not represented as a completed external application.
- Export includes only the approved filter and is idempotent by export ID; failed export leaves applications unchanged.

Reject invalid transitions and stale versions. A failed moderation/application/export leaves the prior state unchanged and visible for retry.

## Security and privacy model

- Single-board scope. Every employer, job, application and export query checks board/role/ownership; public routes expose only published/unexpired jobs and approved apply actions.
- Use one maintained auth mechanism with secure sessions. Moderators verify/publish/expire/export; employers manage own drafts; applicants access own applications; worker cannot moderate.
- Validate employer/job fields, expiry, filters, consent, resume type/size and external URL allowlist; parameterize database access. Escape spreadsheet formulas.
- Store resumes privately and serve authorized downloads. Record audit for verification, moderation, applications, clicks, exports and denied attempts.
- Use synthetic employers/applicants until production approval. Agree resume retention/deletion, consent and offboarding before real applicant data.

## Product-specific safety / design decisions

- Jobs require verified employers and moderator approval; no scraped aggregation or self-publishing.
- Filters are deterministic; no resume ranking or ATS automation.
- Applications require consent; external apply clicks are not represented as completed external applications.
- Expired jobs stop new applications/clicks and remain auditable rather than silently deleted.

These decisions are recorded with Status, Context, Decision and Consequences in `adr/`.
