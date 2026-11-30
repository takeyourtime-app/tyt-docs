# ADR-0003: Public core repositories on GitHub

- **Status:** Accepted
- **Date:** 2026-11-29

## Context
The core code is meant to be seen by clients and recruiters. Client-specific information exists only in each installation's database and server settings (ADR-0005), never in repositories.

## Options considered
1. **Public on GitHub** ⭐: visible without asking; free Actions, Dependabot, CodeQL, secret scanning; where clients and recruiters look.
2. **Private + invited collaborators**: control, but friction; most reviewers won't ask.
3. **Private on GitLab with expiring read access**: same friction.

## Decision
Core repositories are **public** on GitHub, in the Take Your Time organization, MIT licence. No repository contains client data; each installation's server settings and secrets stay on its server.

## Consequences
- Positive: maximum visibility; free security tooling; history is part of the portfolio.
- Negative: everything in the core is visible, including mistakes.
- Rules: no secrets in code, demo data only in public repositories, clean commit messages.

## AI involvement
Options listed with Claude; decision mine.
