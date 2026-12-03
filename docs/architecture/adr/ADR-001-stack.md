# ADR-001 — Next.js full-stack modular application

- **Status:** Accepted
- **Context:** SocietyHub needs admin, resident and gate workflows for one society with up to 200 units. Payment verification, gate hardware and accounting integrations are excluded.
- **Decision:** Use one maintained Next.js full-stack application with server-side modules for units/residents, dues/receipts, complaints and visitor entries. Keep one deployment and one relational database; no multi-society service or external payment/accounting connector.
- **Consequences:** One deployment fits ₹34,000. The client must approve hosting and society workflows. Multi-society SaaS, payment verification or gate hardware requires a new ADR and scope/price review.
