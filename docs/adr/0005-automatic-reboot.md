**English** · [Français](0005-automatic-reboot.fr.md)

# ADR-0005 — Automatic reboot after updates that need it

- **Date:** 2026-12-08
- **Status:** Accepted

## Context

The VPS installs security updates by itself with `unattended-upgrades`.
On 2026-11-23 it installed a new kernel (6.12.118), but the server kept running the old one (6.12.117) until a manual reboot on 2026-12-05.
By default, `unattended-upgrades` never reboots the machine: `Automatic-Reboot` is `false`, so a kernel fix only becomes active when someone thinks of rebooting.

## Options

| Option | Fixes active | Downtime | Effort |
|---|---|---|---|
| A. Manual reboot when `/var/run/reboot-required` appears | When I think of it (12 days this time) | When I choose | Relies on memory |
| **B. Automatic reboot at a fixed night time, only when needed** ✅ | Within a day | About one minute, around 04:00 UTC | One configuration file |
| C. Alert (Prometheus and Grafana), then manual reboot | When I read the alert | When I choose | Needs the observability stack (later) |

Sources:

- `unattended-upgrades` options and defaults: <https://github.com/mvo5/unattended-upgrades>
- Order in which APT reads its configuration files: <https://manpages.debian.org/apt.conf>

## Decision

Option B, in a local file that Debian's package never overwrites: `/etc/apt/apt.conf.d/52unattended-upgrades-local`.

```text
// Orchestra (ADR-0005): reboot automatically when an update needs it
Unattended-Upgrade::Automatic-Reboot "true";
// at 04:00 server time (UTC), not right after the upgrade
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
```

Debian's own `50unattended-upgrades` stays untouched: APT reads the fragments of `apt.conf.d` in lexical order, so `52…` is read after `50…` and its values win.

```mermaid
flowchart LR
    T["apt-daily-upgrade timer<br/>(around 06:00 UTC)"] --> U["unattended-upgrades<br/>installs the updates"]
    U --> Q{"/var/run/reboot-required?"}
    Q -- no --> K["keep running"]
    Q -- yes --> R["reboot at 04:00 UTC<br/>(next night)"]
    R --> D["docker and containerd<br/>start at boot"]
```

Verified on 2026-12-08: `apt-config dump | grep -i "Automatic-Reboot"` shows both values, and `systemctl is-enabled docker containerd` answers `enabled` twice.
The exact commands are in the [VPS runbook](../runbooks/vps.md).

## Consequences

- Positive: kernel and library fixes become active within a day, without anyone thinking about it.
- Negative: about one minute of downtime on some nights; a session still open at 04:00 is cut (`Automatic-Reboot-WithUsers` stays `true`).
- Every hosted service must start again by itself: Docker enabled at boot, and `restart: unless-stopped` for each Compose service.
- Later: an alert when a reboot is pending or did not happen (observability).
