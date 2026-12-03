# ADR-003 — Admin, resident and gate authorization

- **Status:** Accepted
- **Context:** Admins manage the society, residents may only see their own unit and complaints, and gate operators need visitor functions without financial/directory access.
- **Decision:** Use one maintained authentication mechanism with secure sessions and society-scoped authorization. Admins manage units/rates/dues/receipts/complaints/visitor logs; residents read own unit dues/receipts and submit/read own complaints; gate operators create/update visitor entries and see only approved active visitor fields. Worker may compute projections but cannot approve rates, reconcile or resolve. Every query checks society and unit/role scope; anonymous access is denied.
- **Consequences:** No public directory or cross-unit/gate financial access is built. The client must own provisioning/offboarding. Multi-society or richer resident portals need a new ADR and price.
