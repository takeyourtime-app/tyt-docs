# PostgreSQL, with search and overlap rules in the database

**Status: draft** · 10 Dec 2026

TYT stores its data in PostgreSQL (managed by AWS RDS) and uses its own features for rules that other databases leave to code or to extra services:
- **Search:** full-text search with accent removal (`unaccent`) and typo-tolerant word matching (`pg_trgm`), without a separate search service.
- **No overlap:** exclusion constraints refuse overlapping Bookings for one Customer, and for one Professional, so the rule holds even if the code has a bug.

## Considered options
- **SQL Server:** the classic .NET pairing, but paid licences make it much more expensive on AWS, and typo-tolerant search needs more work.
- **MySQL / MariaDB:** cheap and common, but no database-level guard against overlapping times, and weaker typo-tolerant search.

## Consequences
If Search outgrows PostgreSQL, a search service can be added later; the overlap rules stay in the database.
