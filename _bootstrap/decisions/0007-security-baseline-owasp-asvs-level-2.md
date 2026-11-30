# ADR-0007: Security baseline: OWASP ASVS Level 2

- **Status:** Accepted
- **Date:** 2026-11-29

## Context
Security is a central theme of TYT: it handles personal data (guest names and phone numbers) and business accounts. It must be shown and proven, not only claimed.

## Options considered
1. **Best effort** without a reference: hard to prove.
2. **OWASP Top 10**: an awareness list, not a verification standard.
3. **OWASP ASVS Level 2** ⭐: a recognised, testable checklist; Level 2 is the recommended level for applications handling personal data.

## Decision
TYT targets **OWASP ASVS Level 2**, documented in `security/asvs-checklist.md` (each relevant item: how TYT meets it, where it's tested). In addition:
- **Two-step login** (authenticator app) required for staff and owner.
- **Audit log** of security and business actions, not editable by users.
- **Encryption of personal data** (guest names and phone numbers) in the database, with safe search.

## Consequences
- Positive: a concrete, verifiable security story for clients and interviews.
- Negative: more work on authentication, logging, key management and tests.
- Follow-up: threat model; key management procedure in operations; ASVS items marked "not applicable" are justified.

## AI involvement
Standard proposed with Claude; scope chosen by me.
