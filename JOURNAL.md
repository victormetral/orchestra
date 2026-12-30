**English** · [Français](JOURNAL.fr.md)

# Journal

One line per working session.

- 2026-10-20 — Project started: ADR-0001 (name `orchestra`, Uptime Kuma first, local → VPS → AWS), repository created.
- 2026-10-20 — Uptime Kuma running locally (Docker Compose, SQLite, persistent volume, bound to 127.0.0.1).
- 2026-10-21 — Master plan validated; Caddy reverse proxy in front of Uptime Kuma (localhost:8080), direct port removed.
- 2026-10-25 — Reverse proxy switched from Caddy to Nginx 1.30 (ADR-0002); WebSocket headers added and verified (101 in logs).
- 2026-11-02 — Repository basics (.gitignore, .editorconfig, MIT license), README updated, Dependabot, protected main, first Uptime Kuma monitor (Nginx, 200 OK).
- 2026-11-18 — OVHcloud VPS-1 ordered (Debian 13, Gravelines, no commitment).
- 2026-11-19 — VPS secured: SSH keys only, root login disabled, ufw (port 22 only, IPv4 and IPv6), automatic security updates, new kernel loaded.
- 2026-11-21 — Docker Engine 29.10 and Compose v5.8 installed on the VPS from Docker's official apt repository; hello-world test passed.
- 2026-11-22 — ADR-0003 (hosting: OVHcloud VPS-1) and a pull request template.
- 2026-11-23 — ADR-0004: Orchestra hosts FinancePilot, deployed by a restricted user (SSH key limited to one script), with a Mermaid deployment diagram.
- 2026-12-04 — OVHcloud snapshot of the hardened server (`socle-durci-2026-12-04`), taken from the console; no reboot.
- 2026-12-05 — Kernel 6.12.118 activated by a controlled reboot (pending since 2026-11-23); `victormetral.dev` A record points to the VPS.
- 2026-12-07 — DNS completed (AAAA, `www` as a CNAME) and documented; README brought up to date; every Markdown file in English and French.
- 2026-12-08 — Automatic reboot at 04:00 UTC when an update needs it (ADR-0005), checked with `apt-config dump`; first VPS runbook; `financepilot.victormetral.dev` points to the VPS (A + AAAA).
- 2026-12-09 — Orchestra running on the VPS from `/srv/orchestra` (Nginx on `127.0.0.1:8080` only, reached through an SSH tunnel); Uptime Kuma 2 set up with SQLite; runbook section 6. VPS runbook reordered by date (deployment is now section 10), with every section, from first access to the `deploy` user, now written from the server's command history; Mac runbook (tools, signed commits, gitleaks, SSH shortcuts, local stack); debian-lab runbook, compared with the VPS.
- 2026-12-13 — Windows lab: mini PC k12-lab set up (BIOS, local account, Tailscale in unattended mode, Remote Desktop through Tailscale only, no sleep, BitLocker on with TPM and a recovery key) and its runbook.
- 2026-12-20 — k12-lab virtualisation (ADR-0006): VirtualBox 7.2.24 with its Extension Pack and the NAT network `NatNetwork10` (installed on 2026-12-15), VBS and memory integrity turned off following the OpenClassrooms guide (2026-12-16), checked read-only today; runbook section 8, with the rollback. Hardware of k12-lab read in PowerShell (runbook, "The machine").
- 2026-12-26 — k12-lab moved to Lyon: 4G router (TP-Link Archer MR600, Orange Multi-SIM Internet) on Ethernet, reached through Tailscale only; SIM activated in the Orange app, mobile data profile `orange.fr`; restart after a power cut tested; runbook section 7 and Unicode keyboard mode for Windows App.
- 2026-12-29 — HTTPS live on the VPS (ADR-0007): every proxy and Compose file given a banner and end-of-line comments; Pebble rehearsal on the Mac passed for the three names (PR #23); ports 80/443 served by Nginx, Let's Encrypt staging then production (PR #24), with `COMPOSE_FILE` set in a `.env` on the VPS. Certificate-expiry alerts: Uptime Kuma monitors for both sites, e-mailed through Brevo from `alerts.victormetral.dev` (DKIM and DMARC pass, SMTP key limited to the VPS addresses); VPS runbook sections 11 and 12, DNS page updated.
- 2026-12-30 — README updated for the new learning path (cybersecurity, then AI engineering, with OpenClassrooms); FinancePilot described as a personal finance app with a security and AI focus.
