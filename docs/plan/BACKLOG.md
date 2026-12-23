# Backlog
Status: In progress

The one living record of open work. Rows move to Done with the commit that closed them and are
never deleted. Evidence is file + symbol, never a line number. `Verified` is the date the row was
last checked against the tree — not when it was opened.

## Open

| ID | Opened | Verified | Pri | Finding | Evidence | Effort | Acceptance |
|---|---|---|---|---|---|---|---|

None.

## Pending verification

Landed, but the check needs a platform or pipeline not available locally.

| Item | Closed by | Verifies when | Fallback |
|---|---|---|---|
| B1 — GitHub Release page showed the commit message instead of the tag's notes: `actions/checkout` before v6.0.2, without a `ref:` input, replaces the annotated tag with its commit. The publish job in `.github/workflows/release.yml` now fetches the tag again before reading it | `fix: show the tag's notes on the GitHub Release page` (2026-12-23) | The next release's page shows the tag's notes without a manual edit | `gh release edit <tag> --notes-file <file>` |

## Awaiting external

Blocked on a person or third party. **Not counted as open** — no amount of local work closes it.

| Item | Blocked on | Ready when |
|---|---|---|

None.

## Watching

Known, deliberately not scheduled — each with the reason it is not a defect *yet*, the **trigger**
that would promote it to Open, and the date it was last re-read.

| Item | Why not now | Trigger | Re-read |
|---|---|---|---|
| WinGet publishing disabled (`.github/workflows/winget.yml.disabled`, `9cee4e9`) | Reason and re-enable trigger not recorded at the time it was disabled | WinGet distribution is next needed | 2026-11-20 |

## Done

| ID | Finding | Closed by |
|---|---|---|
