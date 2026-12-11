# Public repositories on GitHub

**Status: draft** · 10 Dec 2026

Every TYT repository is public on GitHub under the MIT licence, so anyone, recruiters included, can read the code and its history, and GitHub's free security tooling applies (Dependabot, CodeQL, secret scanning).

## Consequences
No secrets and no real personal data in any repository, ever. Secrets live in AWS Secrets Manager, and locally in `.env` files that git ignores; demo and test data is made up.
