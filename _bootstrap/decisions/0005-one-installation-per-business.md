# ADR-0005: One installation per business, customised through back-office settings

- **Status:** Accepted
- **Date:** 2026-11-29

## Context
TYT must be a demo **and** ready to deliver to real clients. I install and run it for each client as a service. Clients must be upgradable to new versions without losing their settings and branding.

## Options considered
1. **Multi-tenant platform** (all businesses in one installation): one deployment, but tenant isolation adds complexity and risk.
2. **A fork of the code per client**: full freedom, but upgrades become merges and the core drifts.
3. **One installation per business + a client layer of configuration files** (separate repository or branch per client): clean core, but extra repositories to maintain, and settings split between files and database.
4. **One installation per business, all customisation in back-office settings** ⭐: the core is identical for everyone; each installation's settings and branding live in its own database.

## Decision
Option 4.
- Each business has its own installation: own database, own web address.
- The **core** (all `tyt-*` repositories) is identical for every client, contains nothing client-specific, and is released with version numbers.
- **All customisation** (profile, logo, theme, time zone, hours, policy, texts…) is done by the owner in the back-office **Settings**, stored in the database, and recorded in the audit log.
- No configuration files per client, no client repositories, no client code.
- What differs between installations outside the database is only server settings (web address, database connection, secrets), documented in the operations procedures.
- Upgrading = replacing the apps with a newer core version; database migrations keep data and settings.
- The demo is a normal installation loaded by a demo-data command.

## Consequences
- Positive: strong data isolation between clients; the simplest possible upgrades; owners are autonomous; a convincing live demo of customisation.
- Negative: one deployment to run per client; customisation limited to what Settings offers.
- Follow-up: logo storage and upload security; ready-made themes; first-run setup wizard; database migrations that never lose settings.

## AI involvement
Options explored with Claude, including the client-layer approach that was dropped; decision mine.
