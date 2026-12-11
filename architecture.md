# Take Your Time (TYT) — Architecture

**Status: draft** · 10 Dec 2026

How TYT is built. What it does is in [product-definition.md](product-definition.md); capitalised terms are defined in [GLOSSARY.md](GLOSSARY.md); the reasons behind each choice are in [docs/adr/](docs/adr/).

## 1. Parts and repositories
Each part has its own public GitHub repository, under the MIT licence ([ADR-0003](docs/adr/0003-public-repositories-on-github.md)). The parts share only the API contract, never code ([ADR-0001](docs/adr/0001-independent-repositories-contract-first.md)).

| Repository | Holds | Technology |
|---|---|---|
| `tyt-docs` | Product definition, glossary, architecture, decision records | Markdown, Mermaid |
| `tyt-contract` | The API contract | OpenAPI 3.1 (YAML) |
| `tyt-api` | The API and the worker | C#, ASP.NET Core (.NET 10), PostgreSQL |
| `tyt-web` | Customer website | React, Next.js, TypeScript |
| `tyt-mobile` | Mobile app for Customers and Professionals | React Native, Expo, TypeScript |
| `tyt-admin` | Admin back-office | Angular, TypeScript |

## 2. Overview
```mermaid
flowchart LR
    web["Website (Next.js)"] --> api["API (ASP.NET Core)"]
    mobile["Mobile app (Expo)"] --> api
    admin["Admin back-office (Angular)"] --> api
    api --> db[("PostgreSQL")]
    worker["Worker"] --> db
    api --> files[("S3: CIN images, photos")]
    api --> sms["SMS provider"]
    api --> botcheck["Bot check (Turnstile)"]
    api --> push["Expo push service"]
    worker --> push
    push --> mobile
```

## 3. The contract
- **Written first**, by hand, in `tyt-contract/openapi.yaml` (OpenAPI 3.1), from the product definition ([ADR-0001](docs/adr/0001-independent-repositories-contract-first.md)).
- **Released** with a version tag (`v0.1.0`, `v0.2.0`…); a change that breaks existing clients raises the major version.
- **The API** is checked against it in CI: the OpenAPI document ASP.NET Core generates from the code is compared with the contract.
- **The apps** generate their typed API client from it, and can run against a mock server built from it before the API exists.

## 4. Runtime on AWS
Everything runs in the AWS **Paris region**. It is deployed only in a final phase; until then everything runs locally with Docker Compose ([ADR-0008](docs/adr/0008-deployment-in-a-final-phase.md)).

- **Containers on ECS Fargate**, behind a load balancer: the API, the worker and the website ([ADR-0007](docs/adr/0007-containers-on-ecs-fargate.md)).
- **PostgreSQL** on RDS, encrypted at rest.
- **S3** for CIN images and Profile photos. CIN images are also encrypted with their own key, readable only through the Admin Verification screen.
- **Admin back-office:** static files on S3, served by CloudFront.
- **Keys and secrets** in AWS KMS and Secrets Manager, including the key that makes Fingerprints.
- **SMS** through AWS End User Messaging, behind a small interface in the API so the provider can be replaced.

## 5. Data
PostgreSQL enforces rules itself rather than leaving them to code ([ADR-0005](docs/adr/0005-postgresql-enforces-search-and-overlap.md)):
- **Search:** full-text search with accent removal (`unaccent`) and typo-tolerant word matching (`pg_trgm`), with no separate search service.
- **No overlap:** exclusion constraints refuse overlapping Bookings for one Customer, and for one Professional (Gaps included).
- **Audit log:** the API's database role can add and read entries, never change or delete them; only the worker removes entries older than 12 months.

## 6. Sign-in
- Built in the API on **ASP.NET Core Identity** ([ADR-0006](docs/adr/0006-own-sign-in-on-aspnet-core-identity.md)).
- **Browsers** (website, back-office): secure, HttpOnly session cookies. **Mobile app:** a short-lived access token and a refresh token kept in the device's secure storage.
- **SMS codes** are generated and checked by the API; the SMS provider only delivers them.
- **Bot check:** Cloudflare Turnstile, verified by the API before any SMS code is sent.
- **Admins:** a second step from an authenticator app (TOTP).

## 7. Timed work
A **worker**, built from the API's code and run as its own container, checks the database every minute for what is due: expiring requests, outcome questions and their settling, closing Review windows, reminders, hiding phone numbers, deletions under the retention rules ([ADR-0009](docs/adr/0009-timed-work-by-a-sweeping-worker.md)).

## 8. Push notifications
Sent through **Expo's push service**, which hands them to Google (Android) and Apple (iOS). A push carries no personal data: no names, phone numbers or notes. The app loads the details from the API once opened ([ADR-0011](docs/adr/0011-pushes-carry-no-personal-data.md)).

## 9. Docs and contract in project repositories
Each project repository keeps read-only copies, refreshed by hand and committed, so the sync commit's diff shows what changed ([ADR-0002](docs/adr/0002-hand-synced-docs-copy.md)). They are never edited there: a fix goes into the source repository, then the copy is refreshed.

**Docs**, into `docs/tyt-docs/`: `product-definition.md`, `GLOSSARY.md`, `architecture.md` and `docs/`, from `main`. Never this repository's `CLAUDE.md`: Claude Code would load it as instructions for the project repository.

```sh
rm -rf docs/tyt-docs && mkdir -p docs/tyt-docs
git -C ../tyt-docs archive main product-definition.md GLOSSARY.md architecture.md docs | tar -x -C docs/tyt-docs
git add docs/tyt-docs && git commit -m "docs: sync tyt-docs $(git -C ../tyt-docs rev-parse --short main)"
```

**Contract**, into `contract/openapi.yaml`, from a release tag (every repository except `tyt-contract`):

```sh
mkdir -p contract
git -C ../tyt-contract show v0.1.0:openapi.yaml > contract/openapi.yaml
git add contract && git commit -m "chore: use tyt-contract v0.1.0"
```

## 10. Development and delivery
- **GitHub**, public: no secrets and no real personal data in any repository ([ADR-0003](docs/adr/0003-public-repositories-on-github.md)).
- **CI:** GitHub Actions in each repository builds, tests and lints; `tyt-api` also checks the code against the contract.
- **Locally:** Docker Compose runs PostgreSQL and the parts that need it.

## 11. Open questions
1. **Infrastructure tool** that sets up AWS (Terraform or AWS CDK): chosen in the final phase.
2. **Domain names** for the website, the API and the back-office.
3. **Monitoring and alerts:** chosen in the final phase.
4. **SMS delivery:** test that AWS End User Messaging reaches Yas (Telma), Orange and Airtel numbers before launch.
5. **Services outside the EU:** Expo, Google and Apple (pushes) and Cloudflare (bot check) receive some data outside the EU; check them against the transfer rules of Law 2014-038 (product definition §15).
6. **Units of work:** how work on a project repository is described to Claude Code (for example, a contract operation plus the product definition sections it implements).
