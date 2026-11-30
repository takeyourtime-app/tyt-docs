# ADR-0004: Deployment done in the final phase

- **Status:** Accepted
- **Date:** 2026-11-29

## Context
The goal is to finish fast. Deploying each part as it is built means handling hosting, domains and secrets repeatedly during development.

## Options considered
1. **Deploy each part as soon as it's built**: early live demos, repeated setup work.
2. **Deploy everything in a final phase** ⭐: focus on building; one consistent deployment, following a written procedure.

## Decision
Option 2. Until then everything runs locally (Docker Compose) and CI only builds and tests. The final phase covers hosting, production configuration, monitoring, and the operator procedures (installing and upgrading a client).

## Consequences
- Positive: focus; one consistent setup that doubles as the client installation procedure.
- Negative: no live link until the final phase; production issues found later.
- Mitigation: production concerns built in from the start (environment variables, Docker images, health checks).

## AI involvement
None; my decision.
