---
id: "7f4c9a12-8b3d-4e5a-9c1f-2d6e8a4b1093"
title: "Q4 Enterprise Pilot Scoping - Acme Logistics"
date: "2026-12-03T14:00:00Z"
duration: "34m 18s"
profile: "B2B Technical Sales"
speakers: ["Me", "Others"]
source: "Sonarsense"
---

# Q4 Enterprise Pilot Scoping - Acme Logistics

## Summary

### Main Overview
Scoping call with Acme Logistics (VP of Operations and Security Lead) for a 15-seat European rollout of our warehouse routing platform. Both sides aligned on a 30-day pilot starting December 14, with SSO via Okta required before production cutover but optional during the pilot.

### Discussed Topics
- Pilot scope: 15 dispatchers in Rotterdam and Hamburg hubs, real-time webhook alerts into their existing dispatch dashboard.
- Security and EU data residency: customer requires EU-only processing, a signed GDPR DPA, and zero retention of raw voice or uploaded operational PDFs by LLM providers.
- Commercial terms: pilot priced at EUR 1,500 flat for 30 days, credited toward annual contract if converted by January 20.
- Integration blockers: warehouse ERP exports nightly CSV batches; live API sync is planned for Q1, not part of the pilot.

### Decisions
- Start the 30-day pilot on December 14 with 15 seats across Rotterdam and Hamburg.
- Use nightly CSV ingestion for the pilot; defer live ERP API integration to Phase 2.
- Security team accepts our standard EU GDPR DPA with Frankfurt processing and Zero Data Retention LLM terms.

### Action Items
- **Me:** Send the signed GDPR DPA countersigned copy and pilot order form by Friday, December 4.
- **Me:** Share sample CSV schema and SFTP onboarding instructions with Acme IT by Tuesday, December 8.
- **Others (Security Lead):** Confirm Okta SAML metadata delivery date for the January production phase.
- **Others (VP of Operations):** Provide the list of 15 pilot dispatcher emails by December 10.

### Open Questions
- Does the Hamburg hub need German UI localization during the pilot, or is English acceptable for the first 30 days?
- Who signs off on annual procurement above EUR 25,000 if the pilot converts in January?

## Transcript

- **Me:** Thanks for making time today. Goal for the next 30 minutes is to lock the pilot scope for Rotterdam and Hamburg and walk through your security team's questions.
- **Others:** Sounds good. On the operations side we want 15 dispatchers live before the mid-December volume peak. Our main question is whether we need the live ERP connector on day one.
- **Me:** We can run the pilot on your existing nightly CSV export over SFTP. That lets your team validate routing savings in week one without waiting on ERP engineering tickets.
- **Others:** That works for us. Let's defer the live ERP API sync to Q1 and keep the December pilot strictly on nightly CSV.
- **Others:** On security, we reviewed your GDPR DPA. Can you confirm that processing stays in the EU and that LLM providers do not train on or retain our documents?
- **Me:** Confirmed. Processing runs in the EU, speech recognition does not store audio, and AI inference runs with Zero Data Retention enabled and no model training. I will send the countersigned DPA and pilot order form tomorrow.
- **Others:** Perfect. If you also send the CSV schema and SFTP details by Tuesday, our IT team can set up the drop folder before December 10, and I will email the 15 pilot seats by Thursday.
- **Me:** Noted. One last check: does Hamburg need German UI during the pilot, or is English fine for the first 30 days?
- **Others:** Let me verify with the Hamburg hub lead and reply on email by Monday.
