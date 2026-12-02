# Index, wiki, and code structure

**Status:** done

## Goal

Bring this repository in line with the owner's index-creator, information-creator
rules, so every package is mapped, documented, and structured the same way.

## Objective

- Every index lives in `.agents/index/` as `{scope}-index.md`, reachable from `root-index.md`, and no `INDEX.md` remains.
- Human wiki pages live under `wiki/{folder}/`, with an installation page that uses this repository's real commands.
- Release `0.1.1` is logged and indexed.

## Detail

- No behaviour change is intended anywhere. This repository has no source code, so it gets no API module or refactor.
- Version `0.1.1` is a patch: documentation, structure, and a non-breaking API addition.
- `wiki/logs/` keeps its version folders; only its index moves.

## Tasks

| # | Title | Scope | Branch | PR |
|---|---|---|---|---|
| 1 | Task record | Write this record before any work | `plan/index-wiki` | #4 |
| 2 | Wiki pages | Move wiki pages into `wiki/information/` and add an installation page | `docs/wiki-pages` | #5 |
| 3 | Agent guide | Create or rewrite `AGENTS.md` with only this package's own content | `docs/agents-guide` | #6 |
| 4 | Index tree | Move every index into `.agents/index/` and delete `INDEX.md` files | `docs/index-tree` | #7 |
| 5 | Release 0.1.1 | Version bump, changelog, log index row, and closing this record | `release/0.1.1` | this pull request |

## Progress

### Task 1 — plan/index-wiki

- Landed: this record, before any of the work.
- Left: every other task.

### Task 2 — docs/wiki-pages

- Landed: `wiki/information/installation.md`; links updated.
- Left: the index tree, and the release.
- Next task depends on: the `wiki/information/` paths, which the index lists.

### Task 3 — docs/agents-guide

- Added at the owner's request after this record was written; the task list above is updated at release.
- Landed: `AGENTS.md` created to describe only this package: what it is, its layout, and its own coding standards. Generic Git, commit, and indexing rules that come from outside this repository are gone.
- Next task depends on: `AGENTS.md` pointing at `.agents/index/root-index.md`, which the index task creates.

### Task 4 — docs/index-tree

- Landed: `root-index.md`, `project-index.md`, `project-wiki-index.md`, `project-wiki-logs-index.md`, `memory-index.md` under `.agents/index/`; every `INDEX.md` deleted.
- Next task depends on: `project-wiki-logs-index.md`, which the release adds its row to.

### Task 5 — release/0.1.1

- Landed: `wally.toml` version `0.1.1`, `wiki/logs/0/1/1/CHANGELOG.md`, its row in `project-wiki-logs-index.md`,
  the PR column above, and this closing entry.
- Left: nothing. No git tag was created.
- Record closed.
