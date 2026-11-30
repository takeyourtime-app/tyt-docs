# CLAUDE.md — tyt-docs

This file guides Claude Code in the documentation repository of **Take Your Time (TYT)**.
It is public on purpose: it shows how AI is used in this project.

## What this repository is
The **single source of truth** for the **core** TYT product: product, requirements, descriptions of every repository, domain, architecture, security, decisions, standards, design, operations, AI workflow, user guides and interview notes. Other repositories are built from it through requirement extracts.

## Sources of truth (read first)
1. `_bootstrap/product-definition.md`: **validated** description of what TYT is and does. Never contradict it.
2. `_bootstrap/docs-definition.md`: how this repository is organised and written (structure, formats, IDs, bilingual rules, extraction, CI).
3. `_bootstrap/decisions/`: accepted ADRs.

`_bootstrap/` is temporary input. Its content is moved into the final structure during the build (see `BUILD-PLAN.md`), then the folder is deleted.

## Rules
1. **No invention.** Only write what follows from the product definition and the ADRs. If something is missing or unclear, write it as an **open question** (in the file, under "Open questions") and tell me. Never decide a product rule silently.
2. **English is the source; French mirrors it.** Every change to `docs/en/` comes with the same change to `docs/fr/`, in the same pull request, same file names, same IDs. Use the glossary terms in both languages.
3. **IDs are permanent.** Follow the ID format of the docs definition. Never renumber or reuse an ID.
4. **One topic per file**, self-contained, with front matter.
5. **Requirements:** use the template; Given/When/Then acceptance criteria; fill the **Projects** field accurately (it drives extraction).
6. **Core only.** Nothing specific to one client. Installations are customised only through back-office Settings (ADR-0005).
7. **Plain Markdown + Mermaid** only. No screenshots.
8. **Small pull requests:** one build step (or part of one) per pull request.

## Commands
<!-- Filled once tools exist -->
- Lint: `…`
- Check links: `…`
- Check EN/FR parity and IDs: `…`
- Generate extracts: `…`

## Conventions
- Conventional Commits: `docs:`, `chore:`, `ci:`.
- Branches: `docs/<topic>`.

## What the AI must NOT do
- Change the product definition or an accepted ADR without being asked.
- Leave French behind English.
- Add planning content (roadmaps, task lists for development).
- Disable CI checks to make a pull request pass.

## Human responsibilities
- Validating every product rule and requirement
- Reviewing translations
- Final review of every pull request
- Logging notable AI mistakes in `docs/en/ai/ai-mistakes-log.md` (and French)
