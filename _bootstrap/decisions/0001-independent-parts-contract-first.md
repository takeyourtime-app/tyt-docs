# ADR-0001: Independent parts linked only by an OpenAPI contract

- **Status:** Accepted
- **Date:** 2026-11-29

## Context
TYT has a backend, a guest booking website, a back-office and a staff mobile app. Each part must be independent and **replaceable smoothly** by another implementation without changing the others. The project must stay simple.

## Options considered
1. **Monorepo with shared libraries**: less duplication, but parts become coupled.
2. **Microservices backend**: strong independence, far too complex for the product.
3. **Contract-first, one repository per part** ⭐: an OpenAPI spec is the single source of truth between parts.

## Decision
Option 3. The API contract (`tyt-contract`, OpenAPI 3.1) is the **only** thing parts share.
- The API implements the contract and is tested against it.
- Each client generates its own typed API client from a released contract version.
- No code is shared between repositories; visual design is shared as a written spec.
- Each part has its own repository and CI pipeline.
- Technical configuration comes from environment variables; business settings and branding come from the API (back-office Settings, ADR-0005).
- A mock server generated from the contract lets each client run without the real API.

## Consequences
- Positive: any part can be rewritten or replaced; parts can be built in any order; a clear boundary to explain in interviews.
- Negative: some duplication (generated types per client, copied design tokens); contract changes need coordination.
- Follow-up: contract versioning rules; contract checks in each repository's CI.

## AI involvement
Options explored with Claude; decision and the swappability requirement are mine.
