# Deployment in a final phase

**Status: draft** · 10 Dec 2026

Until a final phase, everything runs locally with Docker Compose, and CI only builds and tests. Hosting, production configuration, the tool that sets up AWS, domain names and monitoring are then done together. This keeps the focus on building, and avoids handling hosting, domains and secrets again and again while the parts are being built.

## Considered options
- **Deploying a thin first version early** and growing it: problems specific to production show up early, but the setup work is repeated as each part grows.

## Consequences
Production problems (AWS setup, SMS delivery on Malagasy networks, network conditions in Madagascar) show up late. To limit that, production concerns are built in from the start: configuration from environment variables, Docker images, health checks. SMS delivery can be tested from a development AWS account before then.
