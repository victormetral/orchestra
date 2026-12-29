**English** · [Français](vps.fr.md)

# Runbook — VPS (vps-7307ed5b, Debian 13)

Every command typed on the server ends up here, in the order the server was built, with a way to check it.
The goal: rebuild or repair the VPS later without help, starting from an empty server.
Other runbooks: [Mac](mac.md) · [debian-lab](debian-lab.md) · [k12-lab](k12-lab.md).

```mermaid
flowchart LR
    A["0-3 · Nov 18-19<br/>access, SSH, upgrade, ufw"] --> B["4-6 · Nov 19-23<br/>updates, Docker, deploy"]
    B --> C["7-8 · Dec 4-5<br/>snapshot, reboot"]
    C --> D["9-10 · Dec 5-9<br/>DNS, Orchestra"]
    D --> E["11-12 · Dec 11-29<br/>HTTPS, expiry alerts"]
```

## Conventions

- **Where:** "Mac" means my Terminal tab for orchestra; "VPS" means after `ssh orchestra-vps`.
- **Wait for the prompt** `[PROD] debian@vps-7307ed5b:~$` before pasting anything on the VPS: a line pasted too early is lost, or runs on the Mac.
- **Read the prompt before typing.** Wrong notes from the history: `code …` and `cd ~/Developer/orchestra` typed on the VPS. Those are Mac commands.
- **Every change has a check.** No check, no change.
- **Before a risky change** (SSH, firewall, reboot, big upgrade): take a snapshot first (section 7), and keep a second SSH session open.
- Rescue access if SSH is lost: the KVM console in the OVHcloud customer area.

## 0. First access

The very first steps after delivery (the VPS was ordered on 2026-11-18).
This is the only time a password travels over SSH.

```mermaid
flowchart LR
    K["Mac<br/>~/.ssh/id_ed25519.pub"] -->|"ssh-copy-id<br/>password, once"| A["VPS<br/>~/.ssh/authorized_keys"]
    C["Mac<br/>~/.ssh/config"] -->|"ssh orchestra-vps<br/>key only"| A
```

### 0.1 Send the public key

The key pair `~/.ssh/id_ed25519` already existed on the Mac. Without one, create it first with `ssh-keygen -t ed25519`.

Mac:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub debian@159.173.142.72
```

- The first connection asks to trust the server's host key: answer `yes`.
- Then the password given by OVHcloud at delivery.
- `ssh-copy-id` appends the public key to `~/.ssh/authorized_keys` on the server ([ssh-copy-id](https://manpages.debian.org/trixie/openssh-client/ssh-copy-id.1.en.html)). Only the `.pub` file leaves the Mac; the private key never does.

### 0.2 SSH shortcut

Mac — add the block once (`>>` appends to the end of the file):

```bash
cat >> ~/.ssh/config <<'EOF'

Host orchestra-vps
HostName 159.173.142.72
User debian
IdentityFile ~/.ssh/id_ed25519
IdentitiesOnly yes
SetEnv LC_CTYPE=C.UTF-8
EOF
```

Mac — check:

```bash
grep -c '^Host orchestra-vps' ~/.ssh/config
ssh -G orchestra-vps | grep -E '^(hostname|user|identityfile|setenv) '
ssh orchestra-vps hostname
```

Expected: `1`; then `hostname 159.173.142.72`, `user debian`, `identityfile ~/.ssh/id_ed25519` and `setenv LC_CTYPE=C.UTF-8`; then `vps-7307ed5b`.
`SetEnv` sends Debian a language name it knows (`C.UTF-8`); the whole `~/.ssh/config` is in the [Mac runbook](mac.md#5-ssh-keys-and-shortcuts).
`ssh -G` prints the configuration ssh will really use, without connecting.
If the block was added twice, ssh keeps the first one ("the first obtained value for each directive is used", [ssh_config](https://man.openbsd.org/ssh_config)): remove the duplicate.

### 0.3 A password for the rescue console

SSH will refuse passwords (section 1), but the KVM console of the OVHcloud customer area still asks for one.

Mac — generate it straight into the clipboard, then store it in the Passwords app ("VPS debian"):

```bash
openssl rand -base64 18 | pbcopy
```

VPS — paste it with `Cmd + V` when asked (nothing is displayed while typing):

```bash
passwd
```

`passwd` asks for the current password first, then the new one twice.

VPS — check:

```bash
sudo passwd -S debian
```

Expected: `debian P` followed by the date of the last change (`P` = a usable password).

Wrong note from the history: `openssl rand -base64 18 | pbcopy` typed on the VPS gives `pbcopy: command not found`.
`pbcopy` exists only on macOS: generate on the Mac, paste on the VPS.

## 1. SSH: key only, no root login

Done on 2026-11-19.
Before starting: a second SSH session open (Mac, new tab, `ssh orchestra-vps`) and the KVM console ready. If the new settings break SSH, the open session still works.

```mermaid
flowchart LR
    A["10-hardening.conf (ours)<br/>PasswordAuthentication no"] -->|"read next"| B["50-cloud-init.conf (OVHcloud)<br/>PasswordAuthentication yes<br/>ignored"]
    B --> C["sshd -T<br/>passwordauthentication no"]
```

### 1.1 Look before changing

VPS:

```bash
ls /etc/ssh/sshd_config.d/
sudo cat /etc/ssh/sshd_config.d/*.conf
```

Expected: `50-cloud-init.conf`, written by OVHcloud's image, with `PasswordAuthentication yes`.

### 1.2 Write our file

VPS (the comment stays in French on the server):

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf > /dev/null <<'EOF'
# Durcissement SSH : clé seule, root interdit
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
EOF
```

Debian's `/etc/ssh/sshd_config` starts with `Include /etc/ssh/sshd_config.d/*.conf`: the files are read in alphabetical order, and sshd keeps the first value it gets ("for each keyword, the first obtained value will be used", [sshd_config](https://man.openbsd.org/sshd_config)).
`10-…` comes before `50-…`, so ours wins.

### 1.3 Test, then apply

VPS:

```bash
sudo sshd -t
sudo systemctl reload ssh
```

`sshd -t` (test) prints nothing when the configuration is valid. `reload` rereads the configuration without closing open sessions.

### 1.4 Check

VPS:

```bash
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication) '
```

Expected, four lines: `permitrootlogin no`, `pubkeyauthentication yes`, `passwordauthentication no`, `kbdinteractiveauthentication no`.

Mac — a new tab; a login without the key must be refused:

```bash
ssh -o PubkeyAuthentication=no orchestra-vps
echo "--- test 2 ---"
ssh orchestra-vps hostname
```

Expected: `Permission denied (publickey).`, then `vps-7307ed5b`.

**The trap:** never rename our file to `60-…` and never delete it. OVHcloud's `PasswordAuthentication yes` would apply again, with no error at all. Only `sshd -T` shows the truth.

## 2. Upgrade the system and load the new kernel

Done on 2026-11-19.

VPS:

```bash
sudo apt update
sudo apt full-upgrade
```

`full-upgrade` "will remove currently installed packages if this is needed to upgrade the system as a whole" ([apt](https://manpages.debian.org/trixie/apt/apt.8.en.html)): read the list before answering `Y`.

VPS — is a newer kernel waiting?

```bash
uname -r
ls /boot/vmlinuz-*
```

A newer version in `/boot` than `uname -r` means a reboot is needed (section 8 has the controlled version, with all its checks):

```bash
sudo reboot
```

Mac — after about one minute:

```bash
ssh orchestra-vps
```

VPS — check:

```bash
uname -r
```

Expected: the newest kernel from `/boot`. The key-only login of section 1 survived the reboot.

## 3. Firewall (ufw)

Done on 2026-11-19. Everything coming in is refused except SSH (port 22), in IPv4 and IPv6.

```mermaid
flowchart LR
    I["Internet"] -->|"22/tcp"| S["sshd"]
    I -.->|"any other port"| X["refused<br/>default deny incoming"]
```

VPS:

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw enable
```

**Allow 22 before `enable`**: otherwise the SSH session can drop, the next one is refused, and only the KVM console is left.
`enable` asks `Command may disrupt existing ssh connections. Proceed with operation (y|n)?`: answer `y` ([ufw](https://dyn.manpages.debian.org/trixie/ufw/ufw.8.en.html)).

VPS — check:

```bash
sudo ufw status verbose
```

Expected: `Status: active`, `Default: deny (incoming), allow (outgoing), deny (routed)`, and `22/tcp ALLOW IN Anywhere`, once for IPv4 and once with `(v6)`.
Then, from the Mac, a new connection still works: `ssh orchestra-vps hostname`.

ufw does not protect the ports that Docker publishes: see section 10.3.

## 4. Automatic security updates

### 4.1 Check that they are on (2026-11-19)

`unattended-upgrades` came preinstalled in OVHcloud's Debian image: nothing to install, only to check.

VPS:

```bash
apt-cache policy unattended-upgrades | head -3
cat /etc/apt/apt.conf.d/20auto-upgrades
systemctl list-timers 'apt-daily*' --no-pager
sudo unattended-upgrade --dry-run --debug | tail -5
```

Expected:

- `Installed: 2.12`: a version, not `(none)`.
- `APT::Periodic::Update-Package-Lists "1";` and `APT::Periodic::Unattended-Upgrade "1";`: refresh the package lists and install the upgrades every day ([unattended-upgrades](https://github.com/mvo5/unattended-upgrades)).
- Two timers, each with a next run: `apt-daily.timer` (downloads the lists) and `apt-daily-upgrade.timer` (installs).
- The dry run (`--dry-run`: nothing is installed) ends without an error.

If `20auto-upgrades` is missing, `sudo dpkg-reconfigure -plow unattended-upgrades` creates it: answer "Yes".

### 4.2 Reboot automatically at 04:00 (ADR-0005)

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

## 5. Docker Engine

Done on 2026-11-21 (Docker 29.10.0), from Docker's official apt repository, as [Docker's documentation](https://docs.docker.com/engine/install/debian/) describes.

```mermaid
flowchart LR
    K["docker.asc<br/>Docker's signing key"] --> S["docker.sources<br/>Docker's repository"]
    S --> U["apt update<br/>signatures checked"]
    U --> I["apt install docker-ce …"]
    I --> D["dockerd + containerd<br/>socket root:docker"]
```

### 5.1 Remove conflicting packages

VPS:

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

On a fresh server none of them is installed: `dpkg` prints `no packages found matching …` and nothing is removed.

### 5.2 Add Docker's key and repository

VPS:

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

VPS — the repository file (paste the whole block at once):

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

`<<EOF` has no quotes on purpose: the shell must replace each `$(…)` with the Debian code name and the architecture. Every other block in this runbook uses `<<'EOF'`, which keeps the text exactly as written.

Wrong note from the history: the closing `EOF` line was missing. The shell then waits with a `>` prompt: type `EOF`, then Enter.

VPS — check:

```bash
ls -l /etc/apt/keyrings/docker.asc
cat /etc/apt/sources.list.d/docker.sources
```

Expected: `-rw-r--r-- 1 root root` for the key (everyone may read it, only root may change it), and `Suites: trixie`, `Architectures: amd64` in the file.

### 5.3 Install

VPS:

```bash
sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

`apt-cache policy docker-ce` must show a candidate from `download.docker.com`. `Candidate: (none)` means the repository file is wrong.

### 5.4 Check

VPS:

```bash
docker --version
docker compose version
systemctl status docker --no-pager
ls -l /var/run/docker.sock
sudo docker run --rm hello-world:linux
sudo docker image rm hello-world:linux
```

Expected: `Docker version 29.10.0` (on 2026-11-21), a Compose version (v5.8), `active (running)`, `srw-rw---- 1 root docker` for the socket, then `Hello from Docker!`.
The test image has a fixed tag (`hello-world:linux`), never `latest`, and is removed afterwards.

Wrong note from the history: `docker ps` without `sudo` gives `permission denied`. That is expected: the socket belongs to the `docker` group, and `debian` stays out of it (section 10).

## 6. `[PROD]` prompt and `deploy` user

### 6.1 Coloured `[PROD]` prompt

A red `[PROD]` at the start of every line: the server can never be mistaken for the Mac.

VPS (paste the whole block at once; the comment stays in French on the server):

```bash
cp ~/.bashrc ~/.bashrc.bak
cat >> ~/.bashrc <<'EOF'
# Invite de production : [PROD] en rouge, utilisateur@machine en vert, dossier en bleu
PS1='\[\e[1;31m\][PROD]\[\e[0m\] \[\e[1;32m\]\u@\h\[\e[0m\]:\[\e[1;34m\]\w\[\e[0m\]\$ '
EOF
source ~/.bashrc
```

- `\e[1;31m` turns bold red on, `\e[0m` turns the colours off; `\[` … `\]` tell bash that these codes take no room on the line.
- `\u@\h:\w` = user, machine and current folder.

VPS — check:

```bash
grep -n 'PS1=' ~/.bashrc
```

Expected: three lines from Debian (around lines 60, 62 and 69), then ours at the end of the file.
Bash reads `.bashrc` from top to bottom, so the last `PS1=` wins: the opposite of sshd, which keeps the first value (section 1).
The prompt now reads `[PROD] debian@vps-7307ed5b:~$`, with `[PROD]` in red. To go back: `cp ~/.bashrc.bak ~/.bashrc`.

### 6.2 `deploy` user without any rights

Decision: [ADR-0004](../adr/0004-orchestra-hosts-financepilot.md) (an SSH key restricted to one deploy script). Done on 2026-11-23.
The user exists without any rights; its key and the script come with FinancePilot's deployment.

VPS:

```bash
sudo adduser --disabled-password --comment "Deploy user for GitHub Actions" deploy
```

`--disabled-password`: no password at all, so never a password login. `--comment` fills the description field.

VPS — check:

```bash
id deploy
sudo passwd -S deploy
sudo -l -U deploy
```

Expected:

- `uid=1001(deploy) gid=1001(deploy) groups=1001(deploy),100(users)`: neither `sudo` nor `docker`. `users` is the shared group of ordinary accounts and gives no right.
- `deploy L 2026-11-23 …`: `L` = locked, no usable password.
- `User deploy is not allowed to run sudo on vps-7307ed5b.`

## 7. Snapshot before a risky change

First one on 2026-12-04 (`socle-durci-2026-12-04`).

VPS — the QEMU guest agent must be running: OVHcloud uses it to prepare the file system for a live snapshot ([OVHcloud](https://docs.ovhcloud.com/en/guides/bare-metal-cloud/virtual-private-servers/using-snapshots-on-a-vps)).

```bash
systemctl is-active qemu-guest-agent
```

Expected: `active`.

OVHcloud console (labels are in French):

1. ☰ → "Univers produit" → "Bare Metal Cloud" → "Serveurs privés virtuels (VPS)" → `vps-7307ed5b.vps.ovh.net`.
2. Tab "Vue d'ensemble" → section "Sauvegarde" → line "Snapshot" → "⋯" → "Prendre un Snapshot".
3. Description: `<topic>-YYYY-MM-DD` (for example `socle-durci-2026-12-04`), then "Confirmer".
4. Check: after a few minutes, the "Snapshot" line shows the date.

Only one snapshot exists at a time: a new one replaces the previous one.
Never click "Restaurer" unless you really want to go back: it erases the current state of the server.

## 8. Reboots

### 8.1 Is a reboot pending?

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

### 8.2 Controlled manual reboot

Done on 2026-12-05 (kernel 6.12.118).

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

## 9. DNS

Records and checks: [docs/dns.md](../dns.md).

### 9.1 Add a subdomain that points to the VPS

Done for `financepilot` on 2026-12-08. On the VPS, only one read-only command, to read its addresses.

VPS — the addresses to copy (the IPv4 and the global IPv6 of the public interface):

```bash
ip -brief address show
```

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

## 10. Deploy Orchestra on the VPS

Done on 2026-12-09. Orchestra runs from `/srv/orchestra`, owned by `debian`.
Nginx is published on `127.0.0.1:8080` only: nothing was reachable from the Internet at that step (ports 80/443 and HTTPS: section 11).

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

### 10.1 Check the server (read-only)

VPS:

```bash
groups
docker compose version
ls -ld /opt /srv
git --version
```

Expected: `debian` only (no `docker` group), a Compose version (v5.8.0 on 2026-12-09), `/srv` owned by root and empty, and a Git version (2.47.3).

### 10.2 Get the code

VPS:

```bash
sudo mkdir /srv/orchestra
sudo chown debian:debian /srv/orchestra
git clone https://github.com/victormetral/orchestra.git /srv/orchestra
ls -la /srv/orchestra
```

Expected: every file owned by `debian`. The repository is public, so the server reads it over HTTPS without any secret.
Never `sudo git clone`: the files would belong to root and every `git pull` would need `sudo`.

### 10.3 Start the stack

VPS:

```bash
cd /srv/orchestra
sudo docker compose up -d
sudo docker compose ps
sudo ss -tlnp | grep 8080
```

Expected: two containers `Up`, and port 8080 listening on `127.0.0.1` only (`docker-proxy`).
Docker writes its own firewall rules and bypasses ufw for published ports ([Docker](https://docs.docker.com/engine/network/packet-filtering-firewalls/)): the `127.0.0.1:` prefix in `compose.yaml` is what keeps the port private, not ufw.

### 10.4 Reach Uptime Kuma from the Mac (SSH tunnel)

Mac — a separate tab; the tunnel stays open until `Ctrl + C`:

```bash
ssh -N -L 18080:127.0.0.1:8080 orchestra-vps
```

Then open <http://localhost:18080>.
Port 18080 on the Mac, because 8080 is the local Orchestra and 8081 the local FinancePilot front: `bind [127.0.0.1]:8081: Address already in use` means the port is taken.

### 10.5 First start of Uptime Kuma (once)

Only through the tunnel: the first visitor creates the administrator account.

1. Database: **SQLite**, then "Continuer".
2. Administrator account: on the Mac, `openssl rand -base64 18 | pbcopy`, paste the password twice, then store it in the Passwords app ("Uptime Kuma VPS"). It is never shown on screen.
3. Check: an empty dashboard (the local Uptime Kuma already has its monitors).

## 11. HTTPS: ports 80/443 and the public site

Ports opened on 2026-12-11; HTTPS live on 2026-12-29 ([ADR-0007](../adr/0007-https-acme-pebble.md)).
Nginx's ACME module asks Let's Encrypt for the certificates itself (HTTP-01 challenge on port 80) and renews them on its own; the state (account key, certificates) lives in the named volume `acme-state`.

```mermaid
flowchart LR
    I["Internet"] -->|"80/tcp"| N["nginx<br/>301 to HTTPS<br/>+ ACME challenges"]
    I -->|"443/tcp"| N
    LE["Let's Encrypt"] -->|"HTTP-01: GET /.well-known/acme-challenge/"| N
    N -->|"certificates"| V[("volume acme-state")]
    B["Mac<br/>tunnel localhost:18080"] -->|"127.0.0.1:8080"| N
```

Order followed: Pebble rehearsal on the Mac → Let's Encrypt **staging** on the VPS → Let's Encrypt **production**.
Staging certificates are not trusted by browsers, but staging allows mistakes: production limits failed validations and certificates per name ([Let's Encrypt rate limits](https://letsencrypt.org/docs/rate-limits/)).

### 11.1 Open ports 80 and 443 (2026-12-11)

VPS:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status verbose
```

Expected: `80/tcp` and `443/tcp` `ALLOW IN Anywhere`, each once more with `(v6)`, next to `22/tcp`.

Mac — check from the outside, before any service listens:

```bash
nc -vz -G 5 victormetral.dev 80
echo "--- test 2 ---"
nc -vz -G 5 victormetral.dev 443
```

Expected: `Connection refused` for both: the firewall lets the packet through and nobody answers yet.
A port still closed by ufw gives `timed out` instead.

Docker publishes ports through its own firewall rules, ahead of ufw (section 10.3): for the Docker containers these two ufw rules only write the intent down; they matter for any service started outside Docker.

### 11.2 Let Compose add the VPS file on its own

Decided on 2026-12-29: a `.env` file in `/srv/orchestra` sets `COMPOSE_FILE`, so every `docker compose` command reads both files without `-f compose.yaml -f compose.prod.yaml`.
It is ignored by Git (`.gitignore`), holds no secret, and is read from the project directory even under `sudo`.
An `export COMPOSE_FILE=…` in the shell would not survive `sudo`, which resets the environment.

VPS:

```bash
cd /srv/orchestra
echo "COMPOSE_FILE=compose.yaml:compose.prod.yaml" > .env
ls -l .env
```

Expected: one file of 44 bytes, owned by `debian`.
The separator between the two files is `:` on Linux ([Docker](https://docs.docker.com/compose/how-tos/environment-variables/envvars/#compose_file)).

### 11.3 Start with Let's Encrypt staging

After PR #23, `compose.prod.yaml` mounted `proxy/acme/letsencrypt-staging.conf` as the issuer.

VPS:

```bash
cd /srv/orchestra
git pull
sudo docker compose up -d
sudo docker compose logs --tail=30 nginx
sudo ss -tlnp | grep -E ':(80|443) '
```

Expected: no `[emerg]` or `error` line in the logs, and ports 80 and 443 listening in IPv4 and IPv6 (`docker-proxy`).

Wrong note: `grep :80` without the space also matched `127.0.0.1:8080`. The space after the port number keeps only 80 and 443.

Mac — check (wait about 20 seconds after `up -d`):

```bash
curl -sSI http://victormetral.dev
echo "--- test 2 ---"
curl -sS https://victormetral.dev
echo "--- test 3 ---"
openssl s_client -connect victormetral.dev:443 -servername victormetral.dev </dev/null 2>/dev/null | openssl x509 -noout -issuer -dates
```

Expected on 2026-12-29:

- `HTTP/1.1 301 Moved Permanently` and `Location: https://victormetral.dev/`;
- `curl: (60) SSL certificate problem: unable to get local issuer certificate`: normal, the staging root is not trusted, and TLS checks are never turned off to get past it;
- issuer `(STAGING) Baloney Bulgur YE2` (`(STAGING) Artificial Amaranth YE1` for `financepilot`), valid 64 days, from 2026-12-29 to 2027-03-03.

Wrong note: a test run a few seconds too early answered `tlsv1 alert internal error`: the certificate was not issued yet. Wait, then run it again.

### 11.4 Switch to Let's Encrypt production

One line changes in `compose.prod.yaml`: the issuer file mounted as `/etc/nginx/conf.d/issuer.conf` becomes `proxy/acme/letsencrypt.conf` (PR #24).
Staging and production keep separate state directories inside the volume, so production starts with a new account and new certificates.

VPS:

```bash
cd /srv/orchestra
git pull
sudo docker compose up -d
sudo docker compose logs --tail=30 nginx
```

Expected: `git pull` brings `compose.prod.yaml`, `up -d` recreates `nginx` only (`uptime-kuma` stays `Running`), no `[emerg]` or `error` line.

Mac — check:

```bash
curl -sS https://victormetral.dev
echo "--- test 2 ---"
curl -sS https://www.victormetral.dev
echo "--- test 3 ---"
curl -sS https://financepilot.victormetral.dev
echo "--- test 4 ---"
openssl s_client -connect victormetral.dev:443 -servername victormetral.dev </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -dates
```

Expected on 2026-12-29: `Orchestra`, `Orchestra`, `FinancePilot: coming soon`, then `issuer= /C=US/O=Let's Encrypt/CN=YE1`, `subject= /CN=victormetral.dev`, `notBefore=Dec 29 13:29:17 2026 GMT` and `notAfter=Mar 29 13:29:16 2027 GMT` (90 days; the Mac's `openssl` is LibreSSL, hence the `/C=…/O=…` format).

### 11.5 What the logs show next

- Within seconds of issuance, bots ask for the new names: certificates are published in the public Certificate Transparency logs, which scanners read.
- `400` lines on port 80 are TLS bytes sent to the plain HTTP port: noise, not an attack on Orchestra.
- Every client shows up as `172.18.0.1` when it comes over IPv6: `docker-proxy` relays IPv6 connections from inside the Docker network and hides the real address. To fix before fail2ban (section 13), which needs real addresses.

## 12. Certificate-expiry alerts by e-mail

Done on 2026-12-29. Let's Encrypt no longer sends expiry e-mails: Uptime Kuma is the only alarm if a renewal fails.

```mermaid
flowchart LR
    U["VPS · Uptime Kuma<br/>2 HTTPS monitors"] -->|"SMTP 587, STARTTLS<br/>SMTP key"| R["Brevo<br/>smtp-relay.brevo.com"]
    R -->|"DKIM-signed<br/>alerts.victormetral.dev"| G["Gmail"]
    G -.->|"checks DKIM and DMARC"| D["DNS<br/>docs/dns.md"]
```

Choices:

- **E-mail through Brevo**, not Gmail with an app password: a Brevo SMTP key can only send mail, while a Google app password opens the whole Google account. Brevo is also FinancePilot's planned mail service.
- **Sender domain `alerts.victormetral.dev`**: the apex keeps OVHcloud's mail records untouched, and alerts keep their own reputation. FinancePilot will get its own subdomain.
- **Records added by hand**, not with Brevo's automatic setup: that one would give Brevo write access to the whole zone, including the records that point to the VPS.

### 12.1 Brevo: account, domain, key

Brevo console:

1. Free plan, no credit card; cookies refused; Brevo's promotional e-mails refused.
2. "Expéditeurs, domaines et IP dédiées" → "Domaines" → "Ajouter un domaine": `alerts.victormetral.dev`; branded subdomain skipped (no links in alerts); "Enregistrements DNS individuels" + "Manuelle".
3. Add the four records shown by Brevo in the OVHcloud zone ([docs/dns.md](../dns.md)), then "Vérifier les enregistrements" (four green lines) and "Authentifier le domaine".
4. "SMTP et API" → "Générer une clé SMTP", named `uptime-kuma-vps`, no expiry date: an expired key would stop the alerts silently. The key goes straight into the Passwords app ("Brevo SMTP — uptime-kuma-vps"), never on a shared screen or in a chat.
5. "Sécurité" → "IPs autorisées": `159.173.142.72` and `2001:41d0:305:2100::1:9c19`. Brevo then blocks SMTP and API keys used from any other address.

Docker replaces the container's address (`172.18.x.x`) with the VPS address on the way out (NAT): Brevo sees `159.173.142.72`.
The Mac cannot send with this key: tests go through Uptime Kuma.

### 12.2 Uptime Kuma: notification and monitors

Through the tunnel (section 10.4), "Paramètres" → "Notifications" → "Créer une notification":

| Field | Value |
|---|---|
| Type | Courriel (SMTP) |
| Name | `Brevo - alertes Orchestra` |
| Host / port | `smtp-relay.brevo.com` / `587` |
| Security | "Aucun / STARTTLS (25, 587)"; "Ignorer les erreurs TLS" unchecked |
| User name | the SMTP login shown on Brevo's "SMTP et API" page |
| Password | the SMTP key, pasted from the Passwords app |
| From | `"Orchestra" <uptime@alerts.victormetral.dev>` |
| To | my Gmail address |
| Enabled by default | checked: every new monitor uses it |

"Tester" first, then "Sauvegarder".
The expiry thresholds live in "Paramètres" → "Notifications" → "Expiration du certificat TLS": 7, 14 and 21 days, Uptime Kuma's defaults.

Monitors ("Ajouter une nouvelle sonde"), type HTTP(s), every 60 seconds:

- `Orchestra - victormetral.dev`: `https://victormetral.dev`;
- `FinancePilot - page d'attente`: `https://financepilot.victormetral.dev`;
- for both, "Notification d'expiration du certificat" checked, "Notification d'expiration du nom de domaine" left checked (default), "Ignorer les erreurs liées au certificat SSL/TLS" unchecked.

Expected on 2026-12-29: both `En ligne`, `200 - OK`, certificate expiry 2027-03-29 (89 days), domain expiry 2027-11-23.

### 12.3 Check the e-mail itself

The test e-mail arrived in the inbox, not in spam. Gmail → `⋮` → "Afficher l'original":

- `SPF: PASS` with Brevo's sending address: SPF checks the bounce address, which belongs to Brevo;
- `DKIM: 'PASS' avec le domaine alerts.victormetral.dev`: the signature matches the key published in the DNS;
- `DMARC: 'PASS'`: the signing domain matches the visible sender, which is what DMARC requires.

Limit: Uptime Kuma runs on the VPS it watches. If the whole VPS goes down, nobody is warned; availability will need an outside monitor (observability, Sprint 6).

## Next

Written step by step, as the work is done:

- Section 13: fail2ban, after giving Docker the real IPv6 client addresses
