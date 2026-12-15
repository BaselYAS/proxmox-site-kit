# proxmox-site-kit — rounds notes
One entry per round that changed this repo, newest first (max 20; older in rounds-notes-archive.md).
Backfilled 2026-12-15 by rounds 20261215-1442-docs-backfill-a + 20261215-1448-docs-backfill-a-fix (map: git log ids, notebook changes.json, repo commit hashes in round reports).

### 20261126-1414-site-kit-verbose-finish — Verbose output finished and tested
- Did: Finished the verbose output (numbered steps, OK/FAILED/SKIPPED with times) and fixed two old bugs (`qm guest ping` replaced by `qm agent 102 ping`, static.sh ending with exit 0); tested in nested VM 9100 with a full, re-run and relocate run, commit e93217b local only. (review: READY)
- Didn't / left open: The faster HA wait, Tailscale and Cloudflare steps and an Ubuntu VM were not verified.
- Problems hit: Relocate first showed FAILED rc=1 from the static.sh bug; the report's run A excerpt is spliced wrong under step 3.
- Risks for later: Relocate re-runs show OK instead of SKIPPED.

### 20261126-1406-site-kit-more-verbose-pr — Verbose output written but untested
- Did: Wrote the more verbose output (numbered steps, sub-step lines, a "still working" line every 30 s, recap) as uncommitted code in the repo. (review: NOT READY)
- Didn't / left open: No full kit run, re-run or relocate run was done, nothing committed, and report.md is empty.
- Problems hit: The builder stopped at 14:11 while waiting for the test bed.
- Risks for later: Test VM 9100 was probably left running on the office host (no destroy seen).

### 20261126-1339-site-kit-relocate-on-box — Relocate now runs on the box
- Did: site-kit-relocate.sh now runs on the box with one curl line and questions, sets the host IP last with a rollback if the gateway is silent in 60 s, and adds steps/host_static.sh and steps/pwdetect_fix.sh; old remote mode moved to site-kit-relocate-remote.sh (commit 38e8a29, local). (review: READY)
- Didn't / left open: The HA VM path, real pw-detect, Tailscale and Cloudflare paths and shellcheck were not verified.
- Problems hit: A test of the interactive prompts through script(1) hung and was not debugged.
- Risks for later: Interactive prompts never actually ran, though the code copies ask() from site-kit.sh.

### 20261126-1251-site-kit-safe-dhcp-optio — Safe DHCP option for host
- Did: Added a host "keep/static/dhcp" prompt and steps/host_dhcp.sh with a rollback copy, an /etc/hosts hook and a 60 s auto-restore; tested on a nested PVE 9.3 VM (commit 1993e11, local). (review: NOT READY)
- Didn't / left open: The full kit run in DHCP mode, the 60 s auto-rollback path and relocate over SSH were not verified.
- Problems hit: A hard power-off left the hook file at 0 bytes; fixed with `sync`, but the reboot after the fix was not retested.
- Risks for later: The old dhclient keeps running after switching back to static and could add a second IP and route at the site (review blocker: needs `dhclient -x`).

### 20261126-1143-proxmox-site-kit-one-com — One-command site-kit.sh on the box
- Did: New site-kit.sh runs on the host via one curl command, asks questions, shows a summary, runs detached with a log in /root/site-kit.log; layout 101 Frigate, 102 HA, optional 103/105 (commit 65d14b6, local). (review: READY)
- Didn't / left open: Static host-IP change, Cloudflare, Ubuntu VM, real Tailscale approval, the pw-detect hand-over and the curl-from-GitHub path were not verified.
- Problems hit: Testing found an inherited umask 077 breaking CT create, a Frigate step rc=1 from `grep -c`, and HA's port now being 80.
- Risks for later: Interactive prompts were only tested with env answers.

### 20261112-1141-proxmox-site-kit-public — Kit scrubbed and made public-ready
- Did: Renamed scripts to site-kit-prep.sh, site-kit-relocate.sh and site-kit.conf.example, scrubbed client and personal names, added README, LICENSE, .gitignore, CHANGES.md and UBUNTU_USER/TIMEZONE config values. (review: READY)
- Didn't / left open: No git was run; open question on changing the TIMEZONE default to UTC.
- Problems hit: none noted
- Risks for later: Nothing ran against a real Proxmox host, and new boxes now get the Ubuntu user "admin" by default.

## Git history summary (same work as the rounds above, from git log)
- 2026-11-12: initial one-command Proxmox edge site box (Frigate, HA, Ubuntu, Debian, Cloudflare tunnel, Tailscale) and relocation; Tailscale made optional.
- 2026-11-12: ha_proxy retries 'ha core start' until Home Assistant runs.
- 2026-11-26: site-kit.sh one command on the host (questions, summary, detached run, checks, pw-detect hand-over); Tailscale joins as tag:client by default.
- 2026-11-26: on-box relocate script (static IP set last with 60 s gateway rollback), DHCP bench option, verbose numbered steps.
- 2026-11-26: fixes: Cloudflare keyring chmod 644, pveproxy reload at the very end, prompt input cleanup.
- 2026-11-28: Cloudflare hint says HA is on :80, not :8123.
