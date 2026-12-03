# Pilot specification — TalentPool

Status: **Proposed for client confirmation**. Price: **₹28,000**. Buyer: niche job-board operator. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need, payer and current workflow

Niche job-board operators collect roles through forms and applications in spreadsheets, with inconsistent moderation and expiry. The buyer is one niche job-board operator; the buyer pays the studio **₹28,000** and pays hosting/storage directly. Today the operator reviews employer submissions manually, publishes listings, filters candidates in a spreadsheet and exports applications. The job is to publish jobs through a moderated admin form, filter by location/skills, collect consented applications or external apply clicks, expire listings and export applications. The buyer can show a moderated niche board and a consent-aware applicant pipeline. Success means F1–F4 pass, unmoderated jobs are not public, filters are deterministic, expired jobs stop applications and exports respect resume access/retention.

Current cost baseline to confirm before M1: jobs and applications per month, moderation/admin minutes, current job-board/ATS spend and expired-listing effort. No numeric application-quality or time-saving claim is made.

### Constraints and assumptions

One niche board, one moderator/admin, approved employers, one job schema, one application/export template and one production environment. No ATS automation, paid employer subscriptions, resume ranking or scraped job aggregation. The client supplies employer verification/moderation, job fields/expiry, filter semantics, resume access/retention, external-apply measurement and export fields.

## 2. FRD-level behavior

### Roles and permissions

- **Moderator/admin:** verifies employers, creates/moderates/publishes/expires jobs, manages filters, views applications and exports under policy.
- **Employer:** submits/edits own job drafts and views own listing status; cannot publish without moderation or access other employers' jobs/applicants.
- **Applicant:** browses/filters published jobs, submits a consented application or uses an external apply link and views own submission status; cannot access other applicants or unpublished jobs.
- **Worker/service:** computes filters/expiry and export files; cannot moderate jobs, change employer/applicant data or export without admin action.
- **Anonymous/public:** may view published, unexpired jobs and use external apply under TP-05; no application/admin access.

### F1 — Publish jobs through moderated admin form

- **Actor:** Employer submits; moderator/admin reviews/publishes.
- **Input:** employer identity/verification, job title, description, location, skills, employment type, apply mode and expiry date.
- **Output:** `Job` in `draft → moderated → published` with moderation history.
- **Validation:** required fields, verified employer, bounded text, valid location/skills/expiry and approved apply mode; no scraped jobs.
- **Empty state:** no jobs shows an empty moderation queue and a submit/create action.
- **Error state:** unverified employer, invalid fields/expiry or stale moderation leaves the job unpublished and shows field errors.
- **Permission failure:** employer cannot self-publish or edit another employer's job; applicant/anonymous cannot access drafts; cross-board access is denied.

### F2 — Filter by location and skills

- **Actor:** Applicant/public or moderator.
- **Input:** published job location/skills and filter values.
- **Output:** deterministic filtered job list with match counts/empty state.
- **Validation:** only published/unexpired jobs, approved location semantics and literal/normalized skill matching under TP-03; no ranking.
- **Empty state:** no matches shows a true empty list and a clear-filters action.
- **Error state:** invalid filter values leaves the prior list unchanged and shows a safe validation message.
- **Permission failure:** public cannot access drafts/expired application functions; cross-board filter data is denied.

### F3 — Collect consented applications or external apply clicks

- **Actor:** Applicant submits; worker records external click.
- **Input:** job, applicant contact, resume/file or external apply URL, consent and optional note.
- **Output:** `Application` in `submitted` or `ExternalApplyClick` with job/timestamp/consent.
- **Validation:** published/unexpired job, required contact/consent, resume type/size/access under TP-04 and approved external URL; idempotent retry.
- **Empty state:** no applications/clicks shows a true empty list and the job's apply action.
- **Error state:** expired job, missing consent, invalid resume or external URL leaves no application/click and shows a retryable error.
- **Permission failure:** applicant cannot read others' applications/resumes; employer sees only own jobs under TP-04; anonymous admin access is denied.

### F4 — Expire listings and export applications

- **Actor:** Worker expires; moderator/admin exports.
- **Input:** expiry date/time zone, job status and export filter/fields.
- **Output:** `Job` in `expired`; `ExportBatch` CSV with approved application/job/consent fields.
- **Validation:** expiry prevents new applications/clicks, only authorized jobs/applications are exported, resume access follows TP-04 and formula escaping is enforced.
- **Empty state:** no applications produces a true empty export state.
- **Error state:** export failure is visible/retryable and does not alter applications; expired jobs remain visible as expired, not deleted.
- **Permission failure:** employer/applicant/anonymous cannot export; cross-board/job export is denied.

### State and action rules

Job: `draft → moderated → published → expired`; application: `submitted → reviewed → closed`

- Employer/admin draft: creates `draft`; moderator approval: `draft → moderated → published`; rejection returns to `draft` with reason and no public visibility.
- Expiry time passes: `published → expired`; expired jobs remain readable as expired but reject new applications/external apply clicks.
- Application submission creates `submitted`; moderator/employer review under TP-04 moves `submitted → reviewed`; close moves `reviewed → closed` with reason. No resume ranking occurs.
- External apply click is recorded once per approved retry key and redirects to the approved URL; it is not represented as a completed external application.
- Export includes only the approved filter and is idempotent by export ID; failed export leaves applications unchanged.

## 3. Open decisions

| ID | Decision | Owner | Status | Due gate / build impact |
|---|---|---|---|---|
| TP-01 | Employer verification, moderation roles and rejection/republish rules | Client board operator | **Open — blocker** | M1; blocks F1 |
| TP-02 | Job fields, apply mode, expiry/time zone and expired visibility | Client board operator | **Open — blocker** | M1; blocks F1/F3/F4 |
| TP-03 | Location/skill normalization, filter semantics and empty/tie behavior | Client board operator | **Open — blocker** | M1; blocks F2 |
| TP-04 | Resume access/type/size/retention and employer/applicant permissions | Client board operator + privacy owner | **Open — blocker** | M1; blocks F3/F4 |
| TP-05 | External apply URL allowlist, click measurement and consent/notice | Client board operator + Studio lead | **Open — blocker** | M1; blocks F3 |
| TP-06 | Application export fields, formula escaping and representative fixtures/acceptance signatory | Client owner | **Open — blocker** | M2/M3; blocks acceptance |
| TP-07 | Tax treatment, revisions, warranty/support/cancellation/IP | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved employer, job, filter, resume, external-apply, export and acceptance-owner items must be closed before a development prompt is treated as build-ready.
