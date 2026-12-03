# Cost — TalentPool

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹28,000
- Total in paise for payment APIs: 2800000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,600 | 560000 |
| Implement the approved pilot workflow | ₹15,400 | 1540000 |
| Acceptance tests and defect corrections | ₹4,200 | 420000 |
| Deployment instructions and handover | ₹2,800 | 280000 |
| **Total** | **₹28,000** | **2800000** |

## Payment schedule
- Advance, on accepted quote: ₹14,000 (1400000 paise)
- Final, on the agreed review gate: ₹14,000 (1400000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
ATS automation, paid employer subscriptions, resume ranking, scraped job aggregation. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| TP-01 employer verification/moderation roles/rejection/republish | Client board operator | Open — blocker | M1; blocks jobs |
| TP-02 job fields/apply mode/expiry/time zone/expired visibility | Client board operator | Open — blocker | M1; blocks jobs/applications |
| TP-03 location/skill normalization/filter semantics/empty/ties | Client board operator | Open — blocker | M1; blocks filters |
| TP-04 resume access/type/size/retention/employer/applicant permissions | Client board operator + privacy owner | Open — blocker | M1; blocks resumes/applications |
| TP-05 external apply allowlist/click measurement/consent/notice | Client board operator + Studio lead | Open — blocker | M1; blocks external apply |
| TP-06 application export fields/formula escaping/fixtures/acceptance signatory | Client owner | Open — blocker | M2/M3; blocks export/acceptance |
| TP-07 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
