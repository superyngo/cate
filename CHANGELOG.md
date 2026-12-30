# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

### 2026-12-30

- docs: update to repo-guides 5.13.0 (instructions v10: the pins name the pace the owner may set, `conduct.pace`; no new MUST; new SHOULD `docs.working-preferences`, `conduct.pace`)

### 2026-12-29

- docs: update to repo-guides 5.11.0 (version stamps only; no new MUST, no template hunk applies; new SHOULD `conduct.route-work`)

### 2026-12-26

- docs: update to repo-guides 5.7.1 (version stamps only; `docs.rewrite-compare` and `docs.adapted-source` apply to later changes)
- docs: update to repo-guides 5.6.1 (instructions v9): facts about the host or another repo are found through the host index

### 2026-12-25

- docs: re-pin to repo-guides 5.4.0 (instructions v8): the `conduct.approve-change` pin exempts the in-repo records `conduct.record-now` requires; no new MUST, no hunk skipped

### 2026-12-23

- fix: show the tag's notes on the GitHub Release page instead of the commit message (B1)

### 2026-12-17

- docs: re-pin to repo-guides 5.2.0 (5.1.2 nest-only, 5.1.3 work-only, 5.2.0 new SHOULDs conduct.sync-on-touch/conduct.backup-ledger — none apply here, no new MUST, no template change)

### 2026-12-16

- docs: re-pin to repo-guides 5.1.1 (5.1.0 new SHOULDs docs.backlog-archive/docs.changelog-window/docs.summary-line; 5.1.1 a procedure wording fix): no new MUST, instructions stays v7; threshold checks: BACKLOG Done ≤10 rows, changelog-window not due

### 2026-12-11

- docs: re-pin to repo-guides 5.0.0 (instructions v7; 5.0.0 changes only the work profile): CONTEXT gains `VCS: git`. Skipped instructions v7 hunks: H1 (work MUST rules in the precedence line), H2/H3 (`VCS: none` readings)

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
