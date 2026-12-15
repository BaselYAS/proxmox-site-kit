# proxmox-site-kit/lib/ — shared shell helpers
Backfilled 2026-12-15 (round 20261215-1442-docs-backfill-a).

## Map
- `progress.sh` — sourced by site-kit.sh and site-kit-relocate.sh workers: `plan N`, `part "title" cmd…` (numbered step, 30 s "still working" line,
  OK/FAILED/SKIPPED recap). stdout = full log; person-facing lines also go to `$SK_SCREEN`. Exports show/note/skipped to step scripts.

## Watch out
- steps/*.sh must keep working without it (they define fallback `note`/`skipped`).
