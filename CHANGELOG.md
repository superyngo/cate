# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### 2026-12-10

- docs: adopt repo-guides 4.0.0, replacing the frozen repo-docs: `Guide:` line in `CONTEXT.md`; new `AGENTS.md` (instructions template v6) pins every MUST conduct rule of the dev profile; `CLAUDE.md` is the single line `@AGENTS.md`

### 2026-11-20

- Added docs skeleton: `CONTEXT.md`, `docs/reference/`, `docs/adr/`, `docs/spec/`, `docs/plan/`,
  `docs/debug/`, `docs/audit/`, `docs/plan/BACKLOG.md`.
- Replaced hard-coded language/theme/size/timing claims in `README.md` with pointers to
  `--list-syntaxes` / `--list-themes` and qualitative phrasing.

## v0.1.0 – v0.4.2 (2025-11-17 – 2025-12-01)

Backfilled summary from git tags; no per-release changelog existed before this file.

- **v0.1.0** (2025-11-17) — Initial release: syntax-highlighting `cat` replacement with
  multi-encoding support.
- **v0.1.1** (2025-11-18) — Fixed a build failure on non-Windows platforms.
- **v0.3.0** (2025-11-26) — Added broken-pipe handling, Ctrl+C support, and third-party license
  documentation.
- **v0.3.1** (2025-11-26) — Version bump only.
- **v0.4.0** (2025-11-28) — Added TTY detection and a `--color` argument; performance tuning.
- **v0.4.1** (2025-11-28) — Improved line-number formatting, preserved pipe colors, added shell
  profile support.
- **v0.4.2** (2025-12-01) — Removed pipe detection and simplified color-control logic.
