# AGENTS.md

Instructions for AI agents working in this repository.

## Project

**tyt-docs**: functional and technical documentation of the TYT product. The repository contains only Markdown files, with no code, build or deployment.

## Where things live

| Path | Content |
|---|---|
| `docs/functional/` | Features, user flows, business rules |
| `docs/technical/` | Architecture, data model, integrations, technical decisions |
| `docs/glossary.md` | Domain terms |
| `docs/plans/yyyymm/` | Work plans (`yyyymmdd_name_plan.md`) |

## Rules

1. **Read before writing.** Check the existing docs and the glossary before adding or changing a page, so you don't duplicate content.
2. **One topic per file.** Use kebab-case file names (`user-login.md`), and give each folder a `README.md` index that links to its pages.
3. **Use the glossary.** Use the terms it defines. Add any new domain term to it.
4. **Link, don't copy.** Use relative links between pages. Keep the functional and technical views of the same feature cross-linked.
5. **Stay in scope.** Change only what was asked. Suggest other improvements instead of making them.
6. **No secrets.** Never write credentials, tokens or personal data into the docs.
