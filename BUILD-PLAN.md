# Build plan — tyt-docs

How to build `tyt-docs` from the starter kit with Claude Code, in small reviewed steps.
Each step = **one branch + one pull request**, reviewed by me before the next step.
The documentation is in **English only** (ADR-0008).

Each step creates only its own folders and files, and adds its section's link to `README.md`, so internal links never point to files that don't exist yet. IDs are cited in plain text, and a step cites only IDs that already exist; anything it needs from a later step goes under *Open questions*.

Delete this file in the last step.

---

## Step 0: Seed the repository (done)
1. Template simplified to a plain Markdown repository: code tooling, CI, issue/PR templates and `.env.example` removed; MIT `LICENSE` added.
2. Seed files added: `CLAUDE.md`, `BUILD-PLAN.md`, the `_bootstrap/` folder.
3. Documentation made English-only (ADR-0008, docs definition v3).
4. Committed directly on `main`. Step 1 starts on its own branch.

## Product definition v5 (before Step 2)
We go through `_bootstrap/product-questions.md` together, one topic at a time, and answer at least the questions marked **Before Step 2**. The answers go into `_bootstrap/product-definition.md`, which becomes v5. One branch + one pull request, like the steps: once Step 1 is merged, `main` requires the CI check. Step 1 doesn't depend on it and can run in parallel.

## Step 1: Tooling, templates and README
> Read CLAUDE.md and `_bootstrap/docs-definition.md`. Create:
> - the `templates/` of section 3 except `project-claude` (requirement, nfr, business-rule, adr, project-description, user-guide);
> - the `README.md` landing page (product summary from section 1 of the product definition, no section links yet);
> - the CI checks of section 8 as decided in ADR-0010: `package.json` and `package-lock.json`, `.nvmrc`, `.markdownlint-cli2.jsonc` (line length off; ignore `_bootstrap/`, `BUILD-PLAN.md`, `node_modules/`), `tools/check.ts` with internal links and front matter only, and `.github/workflows/docs.yml` running `npm ci`, `npm run lint` and `npm run check` on every pull request and push to `main`.
>
> Add `node_modules/` to `.gitignore`. Allow `npm run lint` and `npm run check` in `.claude/settings.json`. Fix the lint errors in `README.md` and `CLAUDE.md` (formatting only). Write `check.ts` in plain, erasable TypeScript, because Node runs it without a build step (no enums, namespaces or parameter properties). Don't create `docs/` yet.

Check: CI runs and passes. Then I make the workflow a required check for `main` on GitHub.

## Step 2: Product and decisions
Starts once the product definition is at v5.
> From `_bootstrap/product-definition.md`, write `product/`: sections 1–2 → `vision.md`, section 3 → `roles.md`, sections 4–6 → `features.md`, sections 7–8 → `scope.md`. Describe the booking lifecycle (section 4.2) in words only: its diagram is drawn once, in `domain/booking-lifecycle.md` (Step 3). Name the requirement areas in `features.md` as plain text; each part of Step 4 turns its areas into links. Move the ADRs from `_bootstrap/decisions/` to `docs/decisions/`, add their front matter (title only, section 6), and update the ADR path in CLAUDE.md.

Check: nothing added or lost compared to the product definition; every section of it is in one product file. From now on, product changes are made in `docs/product/` (as `draft`); the product definition stays as the record of what was validated.

## Step 3: Domain
> Write `domain/`: glossary (with the French UI term for each term), entities with business attributes, types and constraints, booking lifecycle with a Mermaid state diagram (linked from `product/features.md`), and business rules in the business rule format. Only from the product definition; open questions where something is missing. The product definition gives few French terms: the others are proposals for my review. Extend `tools/check.ts`: BR- ID format and uniqueness, status values, nothing `Approved` with open questions.

Check: every term in the product definition is in the glossary. **This step needs careful review: everything else depends on it.**

## Step 4: Functional requirements
Do it in three pull requests. Each one turns its areas in `product/features.md` into links.
- 4a: `request`, `availability`, `bookings`, and extend `tools/check.ts`: FR, NFR and ADR ID format (area = file name), uniqueness, references resolve, `Approved` requirements cite only `Approved` business rules, **Projects** values are known repositories (section 5)
- 4b: `services`, `staff`, `dashboard`, `settings`, `setup`
- 4c: `accounts` (including how the mobile app connects to an installation, ADR-0002), `audit`, `localization`

> Write the functional requirements for <files>, using the requirement template, Given/When/Then criteria and an accurate Projects field.

Check: every feature in `product/features.md` maps to at least one requirement (complete after 4c).

## Step 5: Non-functional requirements and threat model
> Write `requirements/non-functional/` (security, privacy, performance, reliability, accessibility, observability, testability, operations) using the NFR template, and `security/threat-model.md` (assets, threats, mitigations citing requirement IDs). Figures the product definition doesn't give (response times, limits, accessibility level) are open questions; the figures in the template are only examples.

## Step 6: Technical decisions, architecture and standards
Two pull requests.
- 6a: technical decisions.
  > List the technical choices that the architecture and the project descriptions need and that no ADR covers yet (at least: backend language and framework, database, authentication with sessions or tokens, searchable encryption of personal data, bot check, logo storage). Write each one as an ADR with status `Proposed`, comparing the options. Don't choose for me.

  Check: I have decided each ADR (status `Accepted`) before 6b.
- 6b: architecture and standards.
  > Write `architecture/` (overview, data model, integration, settings and branding, testing strategy) and `standards/` (API style guide, coding conventions, Git workflow, i18n guide, accessibility). They say *how* and cite the requirement IDs and ADRs they serve (section 4, "What and how"). `settings-and-branding.md` names the design spec in plain text; Step 8 adds the link.

## Step 7: Security
> Write the rest of `security/`: overview, authentication, data protection, audit log, and the OWASP ASVS Level 2 checklist (each relevant item: how TYT meets it and where it's tested, or why it's not applicable; ADR-0007). Cite requirement IDs; don't restate them.

## Step 8: Design spec
> Write `design/design-spec.md`: colours, typography, spacing, components, tone of voice, the ready-made themes (each checked for contrast) and exactly what a theme changes. What the product definition doesn't settle (logo formats, number of themes, contrast level) is an open question. Add the link from `architecture/settings-and-branding.md`.

## Step 9: Project descriptions
One pull request per one or two projects: `overview` → `tyt-contract` → `tyt-api` → `tyt-web` → `tyt-admin` → `tyt-mobile` → `portfolio` (only once we know what this repository is, product questions Q47).
> Write `projects/<repo>.md` following the project description template and section 4 of the docs definition, listing the requirement IDs it covers and citing the ADRs and the architecture, standards, security and design docs it relies on.

## Step 10: Project repository template
> Write `templates/project-claude.md` (the CLAUDE.md block for project repositories, section 7 of the docs definition) and `ai/working-in-project-repos.md` (the sync and implement-by-ID workflow).

Check: with `docs/` copied in and that block in its CLAUDE.md, `tyt-contract` can be started with Claude Code.

## Step 11: AI, guides, interview, operations (first drafts)
> Write `ai/` (workflow, mistakes log from my notes), `guides/` (guest, staff, owner: plain text, step by step), `interview/` (`general.md` and one file per repository in `projects/`, drafted from the project descriptions and ADRs), and `operations/` (installation, upgrade, releases, key management, monitoring) as outlines to finish in the final phase (ADR-0004).

## Step 12: Close the bootstrap
> Move the rules of `_bootstrap/docs-definition.md` into `CONTRIBUTING.md`, keeping the section numbers, and fix its lint errors. Move every question still in `_bootstrap/product-questions.md` into the *Open questions* of the docs file it concerns. Point CLAUDE.md to `docs/` and `CONTRIBUTING.md` as the sources of truth: "docs definition §N" becomes "CONTRIBUTING.md §N", and the build-plan mentions go. Delete `_bootstrap/` and `BUILD-PLAN.md`, and remove their lint ignores.

Check: no reference to `_bootstrap/`, `BUILD-PLAN.md` or "the docs definition" remains, except in ADRs (accepted ADRs are records and aren't edited); CI passes.

---

## Throughout
- Review every pull request yourself: product rules and wording.
- When Claude Code gets something wrong, note it; the notes become `docs/ai/ai-mistakes-log.md` in Step 11.
- Open questions raised by Claude Code come to me before they're decided. An answer is written in the docs file that holds the rule, as `draft`.
