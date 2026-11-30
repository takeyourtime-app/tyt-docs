# ADR-0010: Documentation checks with Node and TypeScript

- **Status:** Accepted
- **Date:** 2026-11-30

## Context
The docs definition (section 8) requires automatic checks on every pull request: Markdown lint, internal links, ID format and uniqueness, references resolve, front matter present, file status consistent with its requirements, **Projects** values are known repositories. A generic linter covers formatting; everything else is specific to tyt-docs and needs a small script. That needs a language and tools.

## Options considered
1. **Node + TypeScript** ⭐: `markdownlint-cli2` for lint, one TypeScript script for the rest. Same language as `tyt-web`, `tyt-admin` and `tyt-mobile`; current Node runs `.ts` files directly, with no build step.
2. **Python**: equally capable, but a language used nowhere else in TYT.
3. **C# / .NET**: reuses my strongest skill, but heavy for a few checks (SDK, project file, compile step).

## Decision
Option 1.
- `package.json` (private, MIT) with `markdownlint-cli2` as the only dev dependency; Node version pinned in `.nvmrc` (current LTS).
- `tools/check.ts` checks internal links and anchors, front matter, ID format and uniqueness, references, status consistency and **Projects** values. No other dependency.
- Commands: `npm run lint` (Markdown lint) and `npm run check` (custom checks), run locally and in `.github/workflows/docs.yml`.
- Built gradually: Step 1 sets up lint, internal links and front matter; ID, reference and status checks are added when the first IDs exist (Steps 3–4).
- External links (to websites) are not checked: they are rare here and would make CI fail when a site is down.

## Consequences
- Positive: one language across the TYT front ends and the doc tooling; small, fast checks with a single dependency.
- Negative: Node is needed to run the checks locally; the custom script is code to maintain.
- Follow-up: add an external link checker later if external links become common.

## AI involvement
Checks and options listed with Claude; choice mine.
