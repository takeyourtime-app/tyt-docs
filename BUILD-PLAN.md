# Build plan — tyt-docs

How to build `tyt-docs` from the starter kit with Claude Code, in small reviewed steps.
Each step = **one branch + one pull request**, reviewed by me before the next step.
The documentation is in **English only** (ADR-0008).

Delete this file in the last step.

---

## Step 0: Seed the repository (done)
1. Template simplified to a plain Markdown repository: code tooling, CI, issue/PR templates and `.env.example` removed; MIT `LICENSE` added.
2. Seed files added: `CLAUDE.md`, `BUILD-PLAN.md`, the `_bootstrap/` folder.
3. Documentation made English-only (ADR-0008, docs definition v3).
4. Commit directly on `main`: `docs: seed tyt-docs with validated sources`. Step 1 starts on its own branch.

## Step 1: Skeleton, templates and checks
> Read CLAUDE.md and `_bootstrap/docs-definition.md`. Create the folder structure of section 3 under `docs/`, the `templates/` (requirement, ADR, project description, user guide), the `README.md` landing page (one link per docs section), and the CI checks of section 8 as decided in ADR-0010: `package.json`, `.nvmrc`, markdownlint config, `tools/check.ts` with internal links and front matter only, workflow in `.github/workflows/docs.yml`. Fill the Commands section of CLAUDE.md. Don't write content yet.

Check: CI runs and passes on the empty structure.

## Step 2: Product and decisions
> From `_bootstrap/product-definition.md`, write `product/` (vision, roles, features, scope). Move the ADRs from `_bootstrap/decisions/` to `docs/decisions/`. Feature lists link to requirement areas; the IDs are created in Step 4.

Check: nothing added or lost compared to the product definition.

## Step 3: Domain
> Write `domain/`: glossary (with the French UI term for each term), entities with attributes, types and constraints, booking lifecycle with a Mermaid state diagram, and business rules with BR- IDs. Only from the product definition; open questions where something is missing. Extend `tools/check.ts`: BR- ID format and uniqueness.

Check: every term in the product definition is in the glossary. **This step needs careful review: everything else depends on it.**

## Step 4: Functional requirements
Do it in three pull requests:
- 4a: `request`, `availability`, `bookings`, and extend `tools/check.ts`: FR/NFR ID format (area = file name), uniqueness, references resolve, status consistency, **Projects** values
- 4b: `services`, `staff`, `dashboard`, `settings`, `setup`
- 4c: `accounts`, `audit`, `localization`

> Write the functional requirements for <files>, using the requirement template, Given/When/Then criteria and an accurate Projects field.

Check: every feature in `product/features.md` maps to at least one requirement.

## Step 5: Non-functional requirements and security
> Write `requirements/non-functional/` (security, privacy, performance, reliability, accessibility, observability, testability, operations) and the `security/` section: overview, threat model, OWASP ASVS Level 2 checklist (relevant items, how TYT meets them, where tested, or justified "not applicable"), authentication, data protection, audit log.

## Step 6: Project descriptions
One pull request per one or two projects, in build order: `overview` → `tyt-contract` → `tyt-api` → `tyt-web` → `tyt-admin` → `tyt-mobile` → `portfolio`.
> Write `projects/<repo>.md` following the project description template and section 4 of the docs definition, listing the requirement IDs it covers.

## Step 7: Architecture and standards
> Write `architecture/` (overview, data model, integration, settings and branding, testing strategy) and `standards/` (API style guide, coding conventions, Git workflow, i18n guide, accessibility).

## Step 8: Design spec
> Write `design/design-spec.md`: colours, typography, spacing, components, tone of voice, the ready-made themes (each checked for contrast) and exactly what a theme changes.

## Step 9: Project repository template
> Write `templates/project-claude.md` (the CLAUDE.md block for project repositories, section 7 of the docs definition) and `ai/working-in-project-repos.md` (the sync and implement-by-ID workflow).

Check: with `docs/` copied in and that block in its CLAUDE.md, `tyt-contract` can be started with Claude Code.

## Step 10: AI, guides, interview, operations (first drafts)
> Write `ai/` (workflow, mistakes log), `guides/` (guest, staff, owner: plain text, step by step), `interview/` (`general.md` and one file per project, drafted from the project descriptions and ADRs), and `operations/` as outlines to finish in the final phase.

## Step 11: Close the bootstrap
> Move the rules of `_bootstrap/docs-definition.md` into `CONTRIBUTING.md`, point CLAUDE.md to `docs/` and `CONTRIBUTING.md` as the sources of truth, delete `_bootstrap/` and `BUILD-PLAN.md`.

Check: no reference to `_bootstrap/` remains; CI passes.

---

## Throughout
- Review every pull request yourself: product rules and wording.
- When Claude Code gets something wrong, add it to the AI mistakes log.
- Open questions raised by Claude Code come back to this conversation, or to me, before they're decided.
