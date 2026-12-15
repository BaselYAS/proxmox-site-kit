# proxmox-site-kit/steps/ — one script per setup step (run ON the Proxmox host)
Backfilled 2026-12-15 (round 20261215-1442-docs-backfill-a).

## What this level is for
Each file is one step called by site-kit.sh / site-kit-relocate.sh (as child bash, with `note`/`skipped` exported from lib/progress.sh;
standalone they fall back to plain echo). All idempotent: existing guest/config → skipped.

## Map
- `host.sh` — host basics (repos, upgrade, tz/NTP, smartmontools, nag off, Tailscale); templated: `__N__` box name filled in by site-kit.sh.
- `frigate.sh` — Frigate in CT 101: detector by GPU (Intel iGPU → OpenVINO GPU + VAAPI; AMD → OpenVINO CPU + VAAPI; none → CPU).
- `ha.sh` — HAOS VM 102 (version pinned `V=18.4`), skipped if VM 102 exists.
- `ha_proxy.sh` — HA trusted proxies = this LAN /24, edits `.storage/http` only while HA core is stopped, backup kept.
- `ubuntu.sh` — optional Ubuntu 24.04 desktop VM 103 from the cloud image.
- `static.sh` — lock host + guests to their CURRENT IPv4, keep MACs.
- `host_static.sh` / `host_dhcp.sh` — switch vmbr0 to static / DHCP (bench); detached, auto-rollback after 60 s, logs /root/site-kit-{static,dhcp}.log.
- `pwdetect_fix.sh` — after a move: point installed pw-detect (settings.json, hub.conf, relays, pw-hub-fwd, tailscale serve) at new addresses; `.before-relocate` backups.

## Watch out
- These change live networking on a remote box: never-strand rule applies (second path in first). The auto-rollback is the safety net, not a plan.
- Version pins (HAOS, Frigate) live inside the step files; bump them here and in README "What you get".
