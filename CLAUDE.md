# proxmox-site-kit — one-command site box setup on Proxmox VE 9 (public GitHub repo)
Backfilled 2026-12-15 (round 20261215-1442-docs-backfill-a). User doc: README.md; internals: docs/DETAILS.md.

## What this level is for
Turns a fresh Proxmox box into a site box: Frigate CT 101, HA VM 102, optional Ubuntu VM 103 / Cloudflare CT 105,
Tailscale, static IPs; then offers the pw-detect installer. Run as root on the box via `bash <(curl … site-kit.sh)`.

## Map
- `site-kit.sh` — main entry: asks questions, shows summary, runs numbered steps detached (log /root/site-kit.log, screen /root/site-kit.screen), `--check` re-verifies.
- `site-kit-prep.sh` — DEPRECATED older remote style (run from a control machine over SSH, old layout incl. CT 104); still works.
- `site-kit-relocate.sh` — at the branch: move host + guests to the new LAN (static), then fixes pw-detect via steps/pwdetect_fix.sh.
- `site-kit-relocate-remote.sh` — runs the relocate on a box remotely.
- `site-kit.conf.example` — answers file for non-interactive runs.
- `steps/` — one script per step, run ON the host (own guide: steps/CLAUDE.md). `lib/progress.sh` — shared progress output (own guide: lib/CLAUDE.md).
- `docs/DETAILS.md` — what each step does in detail. `LICENSE` — MIT-style (public repo).

## Related
- Hub "Add site → copy" gives the pw-detect install command offered at the end (pw-detect / pw-hub repos, part B).
- Playbooks / site records: /home/basel/projects/documents/infra/ (network.md per site).

## Watch out
- PUBLIC repo (raw.githubusercontent URL in README): never commit site names, IPs, tokens; client handover docs never mention Tailscale.
- Every step must stay idempotent ("exists → skipped") — re-running is the documented recovery.
- Network steps (host_static/host_dhcp) self-roll-back after 60 s without gateway/IPv4; keep that safety when editing.
- No rounds have touched this repo yet (history only in git log, see rounds-notes.md).
