# Testing and acceptance — TalentPool

Status: **cases defined; execution not yet recorded**. Use synthetic employers, jobs, applicants, resumes and external URLs. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| TP-F1-P / TP-F1-F | Moderated jobs | **Pass:** a verified employer submits a valid job and the moderator publishes it with history. | **Fail:** unverified employer, invalid fields/expiry or stale moderation leaves the job unpublished; employer cannot self-publish/edit another's job; applicant/anonymous cannot read drafts. |
| TP-F2-P / TP-F2-F | Location/skill filters | **Pass:** filters return the expected published/unexpired jobs under the approved location/skill semantics. | **Fail:** invalid filters leave the prior list unchanged; drafts/expired jobs are absent; no ranking claim occurs; cross-board data is denied. |
| TP-F3-P / TP-F3-F | Applications/external clicks | **Pass:** a valid consented application stores the approved resume/fields; a valid external apply records one click and redirects to the allowlisted URL. | **Fail:** expired job, missing consent, invalid resume/URL creates no application/click; retry does not duplicate; applicant cannot read others; employer access follows TP-04; external click is not called a completed application. |
| TP-F4-P / TP-F4-F | Expiry/export | **Pass:** expiry stops new applications/clicks and the admin exports approved application fields with formula escaping. | **Fail:** expired jobs remain expired, not deleted; no applications is a true empty state; export failure is retryable and leaves applications unchanged; employer/applicant/anonymous cannot export; cross-board access is denied. |

## Moderation, filter and consent checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including rejection, expiry, application review/close and export failure.
- Test location/skill normalization, case/whitespace, multiple skills, empty filters and expired/draft exclusion.
- Replay application submissions and external clicks; confirm no duplicate application/click and correct consent evidence.
- Verify resume access after employer/applicant role changes and retention/deletion under TP-04.

## Security and operational checks

- Public sees only published/unexpired jobs; applicants see own applications; employers see only own jobs under policy; moderator-only export is enforced.
- Resumes, applicant contacts and consent records are absent from logs/public URLs; retention and formula escaping are verified.
- Staging smoke, backup restore and one representative employer/job/filter/application/expiry/export verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security, cross-employer/applicant access, moderation, consent or data-loss defect is accepted. The board operator approves F1–F4, employer/job/filter/resume/external/export rules and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Moderation/filter evidence | Employer/job status, moderation reason and filter result |
| Application/export evidence | Consent/retry key, resume access, external click and export/retry |
| Handover | Accepted limitations, retention owner and client signatory |
