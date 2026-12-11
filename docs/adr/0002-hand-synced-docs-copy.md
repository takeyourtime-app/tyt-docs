# Project repositories hold a hand-synced copy of the docs

**Status: draft** · 10 Dec 2026

Claude Code builds each part from inside that part's repository, so each project repository keeps a read-only copy of the docs in `docs/tyt-docs/`, refreshed by one command from `tyt-docs` `main` and committed; the sync commit's diff shows what changed. The copy leaves out `tyt-docs`' `CLAUDE.md`, which Claude Code would otherwise load as instructions for the project repository. The commands are in [architecture.md §9](../../architecture.md#9-docs-and-contract-in-project-repositories).

## Considered options
- **Git submodule:** no duplicated files, but an update shows only as a new commit id, and submodules are easy to get wrong (forgotten init, detached state).
- **Opening `tyt-docs` side by side:** nothing to copy, but nothing records which docs a repository was built from, and CI can't read them.
