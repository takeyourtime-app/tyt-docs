# ADR-0008: Documentation in English only

- **Status:** Accepted
- **Date:** 2026-11-30

## Context
The first documentation definition (v2) mirrored every file in French, updated in the same pull request, with a CI parity check. That roughly doubles the writing and review effort for every document. The requirement extracts given to Claude Code are in English anyway. The product itself is bilingual (EN/FR) for its users; that is not affected.

## Options considered
1. **Fully bilingual docs** (English source, French mirror): every reader served in their language, but double the work, translation reviews and a parity check that blocks pull requests.
2. **French only for client-facing sections** (product, guides, security overview): less work, but a mixed tree and partial parity rules.
3. **English only** ⭐: one version of every document; the glossary keeps the French UI term for each domain term.

## Decision
Option 3. The documentation is written in English only, in a flat `docs/` tree (no `en/` or `fr/` folders). The glossary gives the French equivalent of each domain term, because the apps are bilingual.

## Consequences
- Positive: half the writing and review effort; no translation drift; simpler tree, front matter and CI.
- Negative: French-speaking clients read the documentation in English.
- Follow-up: if French is needed later (e.g. user guides for clients), decide in a new ADR. Section 9 of the docs definition recommends Astro Starlight partly for its i18n, which no longer matters for that choice.

## AI involvement
Trade-off pointed out by Claude during the review of the bootstrap files; decision mine.
