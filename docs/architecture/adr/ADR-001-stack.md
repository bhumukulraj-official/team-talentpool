# ADR-001 — Next.js full-stack moderated job board

- **Status:** Accepted
- **Context:** TalentPool needs public job browsing/filtering, employer submissions, moderator workflows, applications and exports for one niche board. ATS, scraping and ranking are excluded.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and private resume storage. Use deterministic location/skill filters and an admin moderation queue. Do not add an ATS connector, scraper, resume ranking or payment subscription service.
- **Consequences:** One deployment fits ₹28,000. The client must approve hosting and moderation/retention. ATS integration, scraped aggregation or paid employer subscriptions require a new ADR and scope/price review.
