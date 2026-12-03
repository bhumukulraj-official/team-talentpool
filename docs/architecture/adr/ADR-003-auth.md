# ADR-003 — Moderator, employer and applicant authorization

- **Status:** Accepted
- **Context:** Moderators control publication/exports, employers may only manage their own jobs, and applicants may only access their own applications. Public visitors may browse published jobs.
- **Decision:** Use one maintained authentication mechanism with secure sessions and board-scoped authorization. Moderators verify/publish/expire/export; employers submit/edit own drafts and view own listing status; applicants read published jobs and own applications; worker may compute filters/expiry/exports but cannot moderate. Public routes expose only published/unexpired jobs and approved external apply. Every application/resume query checks role and ownership; anonymous admin access is denied.
- **Consequences:** No public applicant data or cross-employer access is built. The client must own provisioning/offboarding. Employer self-service analytics or public profiles need a new ADR and price.
