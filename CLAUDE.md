# CLAUDE.md — tyt-docs

This file guides Claude Code in the documentation repository of **Take Your Time (TYT)**.
It is public on purpose: it shows how AI is used in this project.

## What this repository is
The **single source of truth** for the **core** TYT product: product, requirements, descriptions of every repository, domain, architecture, security, decisions, standards, design, operations, AI workflow, user guides and interview notes. Other repositories are built from it: each carries a read-only copy of `docs/` and implements requirements by ID (docs definition §7).

## Sources of truth (read first)
1. `_bootstrap/product-definition.md`: **validated** description of what TYT is and does. Never contradict it. From build Step 2, its content is in `docs/product/`, where product changes are then made.
2. `_bootstrap/docs-definition.md`: how this repository is organised and written (structure, formats, IDs, language, use by project repos, CI).
3. `_bootstrap/decisions/`: accepted ADRs.
4. `_bootstrap/product-questions.md`: known gaps in the product definition. Never answer them yourself; when one matters to your work, write it as an open question.

`_bootstrap/` is temporary input. Its content is moved into the final structure during the build (see `BUILD-PLAN.md`), then the folder is deleted.

## Rules
1. **No invention.** Only write what follows from the product definition and the ADRs. If something is missing or unclear, write it as an **open question** (in the file, under "Open questions") and tell me. Never decide a product rule silently.
2. **English only.** The documentation is written in English only. The product stays bilingual (EN/FR): the glossary gives the French UI term for each domain term. Use glossary terms consistently.
3. **IDs are permanent.** Follow the ID format of the docs definition. Never renumber or reuse an ID.
4. **One topic per file**, self-contained, with front matter.
5. **Requirements:** use the template; Given/When/Then acceptance criteria; fill the **Projects** field accurately (it says which repositories implement it). Cite IDs (FR, NFR, BR, ADR) in plain text, and only IDs that exist.
6. **Core only.** Nothing specific to one client. Installations are customised only through back-office Settings (ADR-0005).
7. **Plain Markdown + Mermaid** only. No screenshots.
8. **Small pull requests:** one build step (or part of one) per pull request.

## Commands
Available from build Step 1 (ADR-0010). Run both before declaring a change done.
- Lint: `npm run lint`
- Check links, front matter, IDs, references, statuses: `npm run check`

## Conventions
- Conventional Commits: `docs:`, `chore:`, `ci:`.
- Branches: `docs/<topic>`.

## What the AI must NOT do
- Change the product definition or an accepted ADR without being asked.
- Set any status to `approved` / `Approved`, or an ADR to `Accepted`. New or changed content is always `draft` (ADRs: `Proposed`); only I approve (docs definition §6).
- Add planning content (roadmaps, task lists for development).
- Disable CI checks to make a pull request pass.

## Human responsibilities
- Validating every product rule, requirement and ADR, by setting its status to `approved` / `Accepted` (docs definition §6)
- Final review of every pull request
- Logging notable AI mistakes in `docs/ai/ai-mistakes-log.md`
