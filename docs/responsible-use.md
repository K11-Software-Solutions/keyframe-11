# Responsible-use design requirements

## Separation of purposes

Individual notes and AI conversations belong to the private development experience. The organization track uses separately collected information about workplace conditions and cannot query the private experience. A manager role must never grant access to individual journals, wellbeing histories or inferred health information. No employee-level risk score or workforce ranking is in scope.

## Proposed data boundary

| Data | Default handling |
| --- | --- |
| Private reflections and goals | Local-first, optional retention; user-controlled export and deletion; no employer access |
| AI support input | Send only necessary, user-approved information to the selected provider; disclose retention and limitations before use |
| Organization action plans | Separate workspace; contain work-condition issues and approved improvements, not personal journals |
| AI evaluation fixtures | Synthetic by default; versioned separately; no real employee identifiers |
| Usage and operational logs | Minimal technical events; no journal text, sensitive content or behavioral surveillance |

Do not present aggregate reporting as automatically anonymous. Any future reporting requires independent assessment of group size, repeated-query linkage, differencing and re-identification risk. Avoid demographic slicing of small groups and suppress unsafe outputs. Work with worker representatives and privacy experts before collection.

## Release requirements

- Clear voluntary consent and no penalty for nonparticipation; no AI requirement for accessing basic resources.
- Data inventory, purpose limitation, role-based access tests, secure storage, deletion/export tests and provider retention review.
- No clinical diagnosis, treatment, surveillance, emotion inference, employment decisions, individualized regulated advice or autonomous contact with employers or third parties.
- Accessible interface, plain-language limitations, safe referral routes, and a clear complaint/appeal process.
- Worker and independent expert review, documented threat model, security testing, AI safety evaluation, incident response and rollback procedures.

This is a design proposal, not a statement of implemented controls or compliance. Obtain local legal, occupational health, privacy and security advice before deployment. Any immediate safety concern requires appropriate human or emergency support; the platform must not advertise itself as an emergency service.
