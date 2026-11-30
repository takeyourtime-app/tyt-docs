# `tyt-docs` — Documentation definition (v3)

How the `tyt-docs` repository is organised and written.
Source for the product itself: `_bootstrap/product-definition.md` (validated v4).

---

## 1. Purpose

`tyt-docs` is the **single source of truth** for the **core** Take Your Time product:
- the product: vision, roles, features;
- **all requirements**: functional and non-functional, fully described;
- **extensive descriptions of every repository** that makes up TYT;
- domain, architecture, security, decisions, standards, design, operations, AI workflow, user guides, interview notes.

The other repositories are **built from it**: each one carries a read-only copy of `docs/`, and Claude Code implements requirements by ID (section 7).

**Core only.** TYT is identical for every client; each installation is customised only through the back-office Settings (ADR-0005). Nothing specific to one client (their data, contacts, server settings) is written here.

### Audiences (priority order)
| Rank | Reader | Needs |
|---|---|---|
| 1 | **Me (developer and operator)** | Complete, precise, quick to look things up |
| 2 | **Claude Code** | Self-contained files, unambiguous rules, stable IDs |
| 3 | **Interviewers** | Decisions, trade-offs, architecture, security, testing, AI workflow |
| 4 | **Clients** | Product overview, user guides, proof of quality and security |

### Not in this repository
Planning (no roadmap, no planning issues), client-specific content (data, contacts, server settings), application code (only small doc-tooling scripts), screenshots (diagrams are Mermaid).

---

## 2. Principles
1. **Single source of truth.** Written once here; other repositories reference IDs, never copy and edit.
2. **Complete and precise.** Every requirement has testable acceptance criteria.
3. **Traceable.** Stable IDs, never reused or renumbered.
4. **Self-contained.** One topic per file, front-matter metadata, readable on its own.
5. **English only.** The documentation is written in English. The product itself stays bilingual (EN/FR); the glossary gives the French UI term for each domain term.
6. **Readable on GitHub.** Plain Markdown + Mermaid; no generator-specific syntax.
7. **Docs as code.** Pull requests, CI checks.
8. **No invention.** Content must follow the validated product definition. Anything not covered is written as an **open question**, not decided silently.

---

## 3. Repository structure

```
tyt-docs/
├── README.md                  # Landing page
├── CLAUDE.md                  # Rules for AI in this repo
├── CONTRIBUTING.md            # How to write docs here (from this file, at the end of the build)
├── templates/                 # requirement, adr, project-description, user-guide, project-claude (CLAUDE.md block for project repos)
├── tools/                     # check.ts: links, front matter, IDs, references, status (ADR-0010)
└── docs/                      # Content (tree below)
```

### Content tree
```
docs/
├── product/
│   ├── vision.md              # Vision, delivery model, value proposition
│   ├── roles.md               # Guest, Staff, Owner (super user); Operator (me, outside the app)
│   ├── features.md            # Features per area and per app, linking to requirement IDs
│   ├── scope.md               # Out of scope + backlog
├── domain/
│   ├── glossary.md            # Terms, with their French UI equivalent
│   ├── entities.md            # Business, Settings, Service, StaffMember, Booking, User, AuditEntry, …
│   ├── booking-lifecycle.md   # Pending → Confirmed/Rejected → Cancelled/Completed/NoShow (state diagram)
│   └── business-rules.md      # BR-xxx
├── requirements/
│   ├── functional/
│   │   ├── request.md         # Guest booking request
│   │   ├── availability.md    # Slot calculation
│   │   ├── bookings.md        # Requests to confirm, calendar, lifecycle
│   │   ├── services.md
│   │   ├── staff.md           # Staff, hours, time off
│   │   ├── accounts.md        # Back-office accounts, two-step login, sessions
│   │   ├── audit.md           # Audit log
│   │   ├── dashboard.md
│   │   ├── localization.md    # Languages, translated texts, formats, time zone
│   │   ├── settings.md        # Back-office settings: profile, branding, regional, hours, policy, texts
│   │   └── setup.md           # First-run setup: owner creation, setup wizard, demo data
│   └── non-functional/
│       ├── security.md        # Incl. OWASP ASVS Level 2 target
│       ├── privacy.md         # Personal data encryption, searchable encryption
│       ├── performance.md
│       ├── reliability.md
│       ├── accessibility.md
│       ├── observability.md
│       ├── testability.md
│       └── operations.md      # Installation, upgrade, versioning
├── projects/                  # Extensive description of each repository
│   ├── overview.md            # Map, dependencies, build order, one installation per business
│   ├── tyt-contract.md
│   ├── tyt-api.md
│   ├── tyt-web.md             # Guest booking website
│   ├── tyt-admin.md           # Back-office
│   ├── tyt-mobile.md          # Staff and owner app
│   └── portfolio.md
├── architecture/
│   ├── overview.md            # Context and container diagrams
│   ├── data-model.md          # ER diagram
│   ├── integration.md         # Contract-first flow, versioning, mock server, client generation
│   ├── settings-and-branding.md # How settings, logo and themes are stored, served and applied by each app
│   └── testing-strategy.md
├── security/
│   ├── overview.md            # Security approach, responsibilities
│   ├── threat-model.md        # Assets, threats (e.g. spam requests, account takeover, malicious uploads), mitigations
│   ├── asvs-checklist.md      # OWASP ASVS Level 2: each relevant item → how TYT meets it → where it's tested
│   ├── authentication.md      # Passwords, two-step login, sessions, tokens
│   ├── data-protection.md     # Encryption of personal data, keys, search
│   └── audit-log.md           # What is logged, retention, tamper protection
├── standards/
│   ├── api-style-guide.md
│   ├── coding-conventions.md
│   ├── git-workflow.md
│   ├── i18n-guide.md
│   └── accessibility.md
├── design/
│   └── design-spec.md         # Core design + the ready-made themes and what a theme changes
├── operations/                # For me as operator (written mostly in Phase 7)
│   ├── installation.md        # Install a new client: server settings, owner account command, demo-data command
│   ├── upgrade.md             # Move a client to a new core version
│   └── releases.md            # Versioning of the core, database migrations, release notes
├── decisions/                 # ADRs
├── ai/
│   ├── ai-workflow.md
│   ├── ai-mistakes-log.md
│   └── working-in-project-repos.md # How project repos use tyt-docs (section 7)
├── guides/                    # Plain text, no screenshots, clear and complete
│   ├── guest-guide.md         # How to request a booking
│   ├── staff-guide.md
│   └── owner-guide.md
└── interview/                 # Public
    ├── general.md
    └── <project>.md           # One per repository in projects/
```

---

## 4. Content standards
| Section | Must contain |
|---|---|
| Product | Vision, delivery model, roles, features linked to IDs, out of scope, backlog |
| Domain | Every term with its French UI equivalent; entity attributes with types and constraints; lifecycle diagram; rules with IDs |
| Requirements | Every requirement in the format of section 5. Nothing is built that isn't here |
| Projects | Per repository: purpose, users, scope (MVP / backlog / out), requirement IDs covered, tech and version policy, folder structure, configuration (env variables), quality gates, test plan, definition of done |
| Security | Threat model, ASVS L2 checklist with status per item, authentication, data protection, audit log |
| Operations | Step-by-step procedures for installing and upgrading a client installation |
| Guides | Plain-text step-by-step tasks covering every feature of the role, plus troubleshooting |
| Interview | 4–8 questions per project, concise answers, links to docs |

---

## 5. Requirement format

### IDs
| Prefix | Type | Example |
|---|---|---|
| `BR-` | Business rule | `BR-002` Pending and confirmed bookings block their slot |
| `FR-<AREA>-` | Functional | `FR-BOOKINGS-003` Confirm a pending request |
| `NFR-<AREA>-` | Non-functional | `NFR-SECURITY-004` Rate limiting on booking requests |

**Area code = file name.** The area is the name of the requirement file in upper case, one word, no hyphen: `FR-BOOKINGS-003` lives in `requirements/functional/bookings.md`, `NFR-SECURITY-004` in `requirements/non-functional/security.md`. Numbers have 3 digits. Format: `^(FR|NFR)-[A-Z]+-\d{3}$` and `^BR-\d{3}$`.

Functional areas: `REQUEST`, `AVAILABILITY`, `BOOKINGS`, `SERVICES`, `STAFF`, `ACCOUNTS`, `AUDIT`, `DASHBOARD`, `LOCALIZATION`, `SETTINGS`, `SETUP`.
Non-functional areas: `SECURITY`, `PRIVACY`, `PERFORMANCE`, `RELIABILITY`, `ACCESSIBILITY`, `OBSERVABILITY`, `TESTABILITY`, `OPERATIONS`.

A new area means a new file, and the reverse.

### Template
```markdown
### FR-BOOKINGS-003 — Confirm a pending request

| Field | Value |
|---|---|
| Priority | MVP |
| Roles | Staff, Owner |
| Projects | tyt-contract, tyt-api, tyt-admin, tyt-mobile |
| Business rules | BR-002, BR-005 |
| Status | Draft / Approved |

**User story**
As a staff member, I want to confirm a booking request after calling the guest, so that the appointment is fixed.

**Acceptance criteria**
1. Given a pending booking,
   when a staff member or the owner confirms it,
   then its status becomes `Confirmed` and the slot stays blocked.
2. Given a booking that is not pending,
   when someone tries to confirm it,
   then the action is refused with a clear message (EN/FR).
3. Given a confirmed request,
   then an audit entry records who confirmed it and when.

**Notes**
Guests cannot confirm or change bookings (BR-004).
```

Rules: Given/When/Then criteria (they become tests); the **Projects** field says which repositories implement the requirement.

---

## 6. Language and front matter
- The documentation is written in **English only**.
- The product is bilingual (EN/FR), so the glossary gives the French UI term for each domain term (e.g. *booking request* ↔ *demande de réservation*, *slot* ↔ *créneau*, *time off* ↔ *absence*, *owner* ↔ *responsable*). Glossary terms are used consistently.
- Front matter in every file:
```yaml
---
title: Booking management
status: draft        # draft | approved
---
```
No date field: git records when each file changed.

### Status and approval
A status answers one question: **have I (the maintainer) validated it?** It never says whether something is built.

| Level | Values | Meaning |
|---|---|---|
| File (front matter `status`) | `draft` / `approved` | `draft`: written or changed by Claude Code, not yet validated. `approved`: read and validated. |
| Requirement (`Status` field) | `Draft` / `Approved` | Each requirement is validated on its own. |

- **New or changed content is `draft`.** Any change to an approved file or requirement sets it back to `draft` until it is validated again.
- **Requirement files follow their requirements.** A requirement file is `approved` only when every requirement in it is `Approved`; if any is `Draft`, the file is `draft`. CI checks this.
- **No "Implemented" status.** Progress is not tracked here. Whether a requirement is built is shown in the implementing repository, by tests named after its ID (e.g. `FR-BOOKINGS-003: confirming a pending booking sets it to Confirmed`).
- **Only approved requirements are implemented** (section 7).

Example: Claude Code writes `bookings.md` (all `Draft`, file `draft`) → I approve 8 of 10 requirements (file stays `draft`; those 8 can be implemented) → the last 2 are resolved and approved → the file becomes `approved`.

---

## 7. How project repositories use tyt-docs (ADR-0009)
Claude Code works inside one repository at a time and never reads another one. Each project repository therefore carries a **read-only copy** of `docs/`. There is no extraction tool and no task file: **the requirement is the task.**

1. **Write and approve** in tyt-docs, then commit.
2. **Sync** in the project repository (done by me):
   ```sh
   rsync -a --delete ../tyt-docs/docs/ docs/tyt-docs/
   git commit -m "docs: sync tyt-docs <commit>"
   ```
   The diff shows which requirements changed since the last sync.
3. **Implement by ID** in the project repository: *"Implement FR-BOOKINGS-003"*. Claude Code reads `docs/tyt-docs/projects/<repo>.md`, the requirement, its business rules, the glossary and the standards, implements it and names the tests after the ID. *"What's left?"*: approved requirements for this repository minus the IDs cited in its tests.
4. **Unclear or wrong requirement:** Claude Code stops and asks. I fix it in tyt-docs, approve, sync again.

Each project repository's `CLAUDE.md` includes the block from `templates/project-claude.md`:
- Requirements are in `docs/tyt-docs/`, a read-only copy of tyt-docs. Never edit it.
- Implement only requirements that are `Approved` and whose **Projects** field includes this repository.
- Name tests after the requirement ID.
- If a requirement is unclear or wrong, stop and ask; don't decide.
- Bugs, refactoring and tooling that don't change what the product does are local work and don't need tyt-docs.

## 8. CI checks
Run by `npm run lint` (markdownlint-cli2) and `npm run check` (`tools/check.ts`), see ADR-0010.

Markdown lint · broken internal links · ID format and uniqueness · references resolve · front matter present · file status consistent with its requirements · **Projects** values are known repositories.

## 9. Published version (option, Phase 7)
Markdown stays the source; a static site can be generated later. Recommended: **Astro Starlight** (built-in i18n). Alternatives: Docusaurus, Zensical. Material for MkDocs is excluded (end of life, November 2026). Decision in an ADR at Phase 7.

## 10. Definition of done (per document)
- [ ] Follows its template and section 4
- [ ] IDs valid, references resolve
- [ ] CI passes
