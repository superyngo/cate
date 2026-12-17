# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### 2026-12-17

- docs: re-pin to repo-guides 5.2.0 (5.1.2 nest-only, 5.1.3 work-only, 5.2.0 new SHOULDs conduct.sync-on-touch/conduct.backup-ledger — none apply here, no new MUST, no template change)

### 2026-12-16

- docs: re-pin to repo-guides 5.1.1 (5.1.0 new SHOULDs docs.backlog-archive/docs.changelog-window/docs.summary-line; 5.1.1 a procedure wording fix): no new MUST, instructions stays v7; threshold checks: BACKLOG Done â¤10 rows, changelog-window not due

### 2026-12-11

- docs: re-pin to repo-guides 5.0.0 (instructions v7; 5.0.0 changes only the work profile): CONTEXT gains `VCS: git`. Skipped instructions v7 hunks: H1 (work MUST rules in the precedence line), H2/H3 (`VCS: none` readings)

### 2026-12-10

- docs: adopt repo-guides 4.0.0, replacing the frozen repo-docs: `Guide:` line in `CONTEXT.md`; new `AGENTS.md` (instructions template v6) pins every MUST conduct rule of the dev profile; `CLAUDE.md` is the single line `@AGENTS.md`

### 2026-11-20

- Added docs skeleton: `CONTEXT.md`, `docs/reference/`, `docs/adr/`, `docs/spec/`, `docs/plan/`,
  `docs/debug/`, `docs/audit/`, `docs/plan/BACKLOG.md`.
- Replaced hard-coded language/theme/size/timing claims in `README.md` with pointers to
  `--list-syntaxes` / `--list-themes` and qualitative phrasing.

## v0.1.0 â v0.4.2 (2025-11-17 â 2025-12-01)

Backfilled summary from git tags; no per-release changelog existed before this file.

- **v0.1.0** (2025-11-17) â Initial release: syntax-highlighting `cat` replacement with
  multi-encoding support.
- **v0.1.1** (2025-11-18) â Fixed a build failure on non-Windows platforms.
- **v0.3.0** (2025-11-26) â Added broken-pipe handling, Ctrl+C support, and third-party license
  documentation.
- **v0.3.1** (2025-11-26) â Version bump only.
- **v0.4.0** (2025-11-28) â Added TTY detection and a `--color` argument; performance tuning.
- **v0.4.1** (2025-11-28) â Improved line-number formatting, preserved pipe colors, added shell
  profile support.
- **v0.4.2** (2025-12-01) â Removed pipe detection and simplified color-control logic.
