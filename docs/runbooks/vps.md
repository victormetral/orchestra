**English** · [Français](vps.fr.md)

# Runbook — VPS (vps-7307ed5b, Debian 13)

Every command typed on the server ends up here, in order, with a way to check it.
The goal: rebuild or repair the VPS later without help.

## Conventions

- **Where:** "Mac" means my Terminal tab for orchestra; "VPS" means after `ssh orchestra-vps`.
- **Wait for the prompt** `[PROD] debian@vps-7307ed5b:~$` before pasting anything on the VPS: a line pasted too early is lost, or runs on the Mac.
- **Every change has a check.** No check, no change.
- **Before a risky change** (SSH, firewall, reboot, big upgrade): take a snapshot first (section 1), and keep a second SSH session open.
- Rescue access if SSH is lost: the KVM console in the OVHcloud customer area.

## 1. Snapshot before a risky change

OVHcloud console (labels are in French):

1. ☰ → "Univers produit" → "Bare Metal Cloud" → "Serveurs privés virtuels (VPS)" → `vps-7307ed5b.vps.ovh.net`.
2. Tab "Vue d'ensemble" → section "Sauvegarde" → line "Snapshot" → "⋯" → "Prendre un Snapshot".
3. Description: `<topic>-YYYY-MM-DD` (for example `socle-durci-2026-12-04`), then "Confirmer".
4. Check: after a few minutes, the "Snapshot" line shows the date.

Only one snapshot exists at a time: a new one replaces the previous one.
Never click "Restaurer" unless you really want to go back: it erases the current state of the server.

## 2. Automatic updates and reboot (ADR-0005)

Decision: [ADR-0005](../adr/0005-automatic-reboot.md). Done on 2026-12-08.

VPS — look at Debian's defaults (all commented out with `//`, so the defaults apply: no automatic reboot):

```bash
grep -n "Automatic-Reboot" /etc/apt/apt.conf.d/50unattended-upgrades
```

VPS — create the local file (Debian's file stays untouched; `52…` is read after `50…`):

```bash
sudo tee /etc/apt/apt.conf.d/52unattended-upgrades-local > /dev/null <<'EOF'
// Orchestra (ADR-0005): reboot automatically when an update needs it
Unattended-Upgrade::Automatic-Reboot "true";
// at 04:00 server time (UTC), not right after the upgrade
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
EOF
```

VPS — check what APT really reads, then that containers can start again after a reboot:

```bash
apt-config dump | grep -i "Automatic-Reboot"
systemctl is-enabled docker containerd
```

Expected: `Automatic-Reboot "true";` and `Automatic-Reboot-Time "04:00";`, then `enabled` twice.

## 3. Is a reboot pending?

VPS:

```bash
ls -l /var/run/reboot-required*
uname -r
ls /boot/vmlinuz-*
uptime -p
```

- `reboot-required` exists → a reboot is pending; `reboot-required.pkgs` lists the packages that asked for it.
- `uname -r` is the running kernel; `/boot` holds the installed ones. A newer kernel in `/boot` waits for a reboot.
- `uptime -p` tells how long the server has been running.

## 4. Controlled manual reboot

```mermaid
flowchart LR
    C["checks<br/>sshd -t · ufw status"] --> R["sudo systemctl reboot"]
    R --> W["wait about 1 min"]
    W --> S["ssh orchestra-vps"]
    S --> V["uname -r · flag gone · uptime"]
```

VPS — make sure SSH will come back:

```bash
sudo sshd -t
sudo ufw status
```

Expected: `sshd -t` prints nothing; ufw is `active` and allows `22/tcp` (IPv4 and IPv6).

VPS — reboot (the SSH session is closed, the Mac prompt comes back):

```bash
sudo systemctl reboot
```

Mac — after about one minute (if `Connection refused`, wait 30 seconds and try again):

```bash
ssh orchestra-vps
```

VPS — check:

```bash
uname -r
ls -l /var/run/reboot-required*
uptime -p
```

Expected: the newest kernel, `No such file or directory` for the flag (`/var/run` lives in memory), and a few minutes of uptime.

## 5. DNS

Records and checks: [docs/dns.md](../dns.md).

### 5.1 Add a subdomain that points to the VPS

Done for `financepilot` on 2026-12-08. Nothing is typed on the VPS.

OVHcloud console (labels are in French):

1. "Domaines & DNS" → `victormetral.dev` → tab "Zone DNS".
2. "+ Créer un enregistrement" → "Mode simple" → type "A", sub-domain `financepilot`, target `159.173.142.72`, TTL "Par défaut".
3. Check the preview (`financepilot.victormetral.dev. IN A 159.173.142.72`), then "Ajouter".
4. Same again with type "AAAA" and target `2001:41d0:305:2100::1:9c19` (paste it, never type it).
5. Check: the record count under the table grows by two.

Mac — check (replace `financepilot` with the new name):

```bash
dig +short financepilot.victormetral.dev A @dns17.ovh.net
echo "--- test 2 ---"
dig +short financepilot.victormetral.dev AAAA @dns17.ovh.net
echo "--- test 3 ---"
dig +short financepilot.victormetral.dev @1.1.1.1
```

Expected: the IPv4 address, the IPv6 address, then the IPv4 address again from a public resolver.
If the last answer is empty, someone asked for the name before it existed: wait 60 seconds (negative cache) and run it again.

Never use a CNAME for a name that will also carry TXT records (e-mail services ask for them).
Never click "Restaurer" in the zone history: it brings back an older zone and removes the newer records.

## 6. Deploy Orchestra on the VPS

Done on 2026-12-09. Orchestra runs from `/srv/orchestra`, owned by `debian`.
Nginx is published on `127.0.0.1:8080` only: nothing is reachable from the Internet yet (ports 80/443 and HTTPS come next).

```mermaid
flowchart LR
    B["Mac browser<br/>localhost:18080"] --> T["ssh -L tunnel<br/>port 22, encrypted"]
    T --> N["VPS 127.0.0.1:8080<br/>nginx"]
    N --> K["uptime-kuma :3001<br/>SQLite in a volume"]
```

Choices:

- **`/srv/orchestra`**: `/srv` holds "site-specific data which is served by this system" ([FHS 3.0](https://specifications.freedesktop.org/fhs/latest/srv.html)), and the distribution leaves it alone. FinancePilot will get its neighbour, `/srv/financepilot`, owned by `deploy`.
- **`debian` stays out of the `docker` group**: that group "grants root-level privileges" ([Docker](https://docs.docker.com/engine/install/linux-postinstall/)). Every Docker command uses `sudo`.
- **SQLite for Uptime Kuma**: a single file in the volume, almost no memory, one file to back up. MariaDB targets setups with hundreds of monitors ([linuxiac](https://linuxiac.com/uptime-kuma-2-0-arrives-with-mariadb-support-modern-ui-refresh/)); moving from SQLite to MariaDB later is not supported ([Uptime Kuma wiki](https://github.com/louislam/uptime-kuma/wiki/Migration-From-v1-To-v2)).

### 6.1 Check the server (read-only)

VPS:

```bash
groups
docker compose version
ls -ld /opt /srv
git --version
```

Expected: `debian` only (no `docker` group), a Compose version (v5.8.0 on 2026-12-09), `/srv` owned by root and empty, and a Git version (2.47.3).

### 6.2 Get the code

VPS:

```bash
sudo mkdir /srv/orchestra
sudo chown debian:debian /srv/orchestra
git clone https://github.com/victormetral/orchestra.git /srv/orchestra
ls -la /srv/orchestra
```

Expected: every file owned by `debian`. The repository is public, so the server reads it over HTTPS without any secret.
Never `sudo git clone`: the files would belong to root and every `git pull` would need `sudo`.

### 6.3 Start the stack

VPS:

```bash
cd /srv/orchestra
sudo docker compose up -d
sudo docker compose ps
sudo ss -tlnp | grep 8080
```

Expected: two containers `Up`, and port 8080 listening on `127.0.0.1` only (`docker-proxy`).
Docker writes its own firewall rules and bypasses ufw for published ports ([Docker](https://docs.docker.com/engine/network/packet-filtering-firewalls/)): the `127.0.0.1:` prefix in `compose.yaml` is what keeps the port private, not ufw.

### 6.4 Reach Uptime Kuma from the Mac (SSH tunnel)

Mac — a separate tab; the tunnel stays open until `Ctrl + C`:

```bash
ssh -N -L 18080:127.0.0.1:8080 orchestra-vps
```

Then open <http://localhost:18080>.
Port 18080 on the Mac, because 8080 is the local Orchestra and 8081 the local FinancePilot front: `bind [127.0.0.1]:8081: Address already in use` means the port is taken.

### 6.5 First start of Uptime Kuma (once)

Only through the tunnel: the first visitor creates the administrator account.

1. Database: **SQLite**, then "Continuer".
2. Administrator account: on the Mac, `openssl rand -base64 18 | pbcopy`, paste the password twice, then store it in the Passwords app ("Uptime Kuma VPS"). It is never shown on screen.
3. Check: an empty dashboard (the local Uptime Kuma already has its monitors).

## To be written (backfill of earlier work)

Read-only commands will first record the real configuration, then each part gets its section:

- SSH access by key, password and root login disabled
- Firewall (ufw)
- Installation of `unattended-upgrades`
- Docker Engine from Docker's official repository
- `deploy` user (ADR-0004)
- Coloured `[PROD]` prompt
