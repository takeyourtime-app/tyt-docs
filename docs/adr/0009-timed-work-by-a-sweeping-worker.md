# Timed work by a worker that sweeps the database

**Status: draft** · 10 Dec 2026

Rules that fire at a time rather than on a click (request expiry, outcome questions and their settling, Review windows, reminders, hiding phone numbers, retention deletions) are run by a worker: a second container, built from the API's code, that checks the database every minute for what is due. Each sweep reads the current state, so nothing has to be cancelled when a Booking changes, and after downtime the next sweep catches up by itself.

## Considered options
- **A job library** (Hangfire, Quartz.NET): one scheduled job per future action, with precise timing, but each job must be cancelled or moved whenever its Booking changes.
- **AWS EventBridge Scheduler with SQS:** scales much further, but adds AWS-only parts that don't run locally.

## Consequences
Timed actions happen up to a minute late.
