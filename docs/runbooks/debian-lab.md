**English** · [Français](debian-lab.fr.md)

# Runbook — debian-lab (Debian 13 virtual machine in UTM)

My practice server: a Debian 13 virtual machine in UTM on the Mac, to learn Linux and rehearse every VPS gesture before doing it for real.
Ansible will run here first. Other runbooks: [Mac](mac.md) · [VPS](vps.md) · [k12-lab](k12-lab.md).

```mermaid
flowchart LR
    T["Mac Terminal<br/>orchestra tab"] -->|"ssh debian-lab<br/>key only"| VM["debian-lab<br/>192.168.64.3"]
    U["UTM window"] -->|"serial console ttyAMA0<br/>rescue, asks a password"| VM
```

## Conventions

- **Where:** "Mac" means my Terminal tab for orchestra; "VM" means after `ssh debian-lab`.
- **Wait for the prompt** `victor@debian-lab:~$` before pasting anything on the VM.
- **The UTM window is the rescue console**, not a Terminal: it asks for a login and a password. Wrong note from 2026-12-09: `ssh debian-lab` typed there, as a login name.
- **Every change has a check.** No check, no change.

## debian-lab and the VPS

What was checked on 2026-12-09, side by side:

| | debian-lab | VPS |
| --- | --- | --- |
| Processor | `aarch64` (Apple silicon) | `x86_64` |
| Debian | 13.7 | 13.8 |
| Kernel | 6.12.115 | 6.12.118 |
| User | `victor`, in the `sudo` group | `debian` |
| `/etc/ssh/sshd_config.d/` | `10-hardening.conf` only | `10-hardening.conf` + OVHcloud's `50-cloud-init.conf` |
| `unattended-upgrades` | not installed | installed (VPS section 4) |
| Rescue | UTM serial console | OVHcloud KVM console |

The lab lags behind the VPS. To rehearse faithfully, it must catch up first (see "Next").

## 0. The virtual machine and first access

Created in UTM during Sprint 0 (October 2026). This part is older than the command history: only the result is recorded here.

VM — check:

```bash
cat /etc/debian_version
uname -m
ip -brief address show
getent passwd victor
groups
ssh-keygen -lf ~/.ssh/authorized_keys | awk '{print $1, $NF}'
```

Expected: `13.7`, `aarch64`, `192.168.64.3/24` on `enp0s1`, `victor:x:1000:1000:Victor Metral,,,:/home/victor:/bin/bash`, `sudo` among the groups, and `256 (ED25519)`: one key, of type ED25519.

- `192.168.64.3` is an address of UTM's shared network: the VM is reachable from the Mac only.
- The key comes from the Mac with `ssh-copy-id`, as for the VPS ([VPS, section 0.1](vps.md#01-send-the-public-key)). The `debian-lab` shortcut is in the [Mac runbook, section 5](mac.md#5-ssh-keys-and-shortcuts).

## 1. Upgrade the system

Done during Sprint 2 (November 2026), before the VPS.

VM:

```bash
sudo apt update
sudo apt full-upgrade
sudo reboot
```

Same gestures and same checks as on the VPS: [VPS, section 2](vps.md#2-upgrade-the-system-and-load-the-new-kernel).

## 2. Firewall (ufw)

Done during Sprint 2, **before** SSH (on the VPS, SSH came first: both orders work, as long as port 22 is allowed before `enable`).

VM:

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status verbose
```

Expected: the same as on the VPS ([VPS, section 3](vps.md#3-firewall-ufw)): `Status: active`, incoming denied, `22/tcp ALLOW IN Anywhere` in IPv4 and IPv6.

## 3. SSH: key only, no root login

Done during Sprint 2: the rehearsal of [VPS, section 1](vps.md#1-ssh-key-only-no-root-login).

VM (the comment stays in French on the VM):

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf > /dev/null <<'EOF'
# Durcissement SSH : répétition du futur VPS
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
EOF
sudo sshd -t
sudo systemctl reload ssh
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication) '
```

Here the file is alone in `sshd_config.d/`: there is no cloud-init file, so OVHcloud's `PasswordAuthentication yes` trap does not exist. The file keeps the same name anyway, so that the rehearsal matches the VPS.

VM — check without `sudo`:

```bash
ls /etc/ssh/sshd_config.d/
cat /etc/ssh/sshd_config.d/10-hardening.conf
```

Mac — a login without the key must be refused:

```bash
ssh -o PubkeyAuthentication=no debian-lab
```

Expected: `10-hardening.conf` only, the five lines above, then `Permission denied (publickey).`

## 4. Language settings

VM — check:

```bash
locale | head -3
```

Expected: `LANG=en_US.UTF-8`, `LANGUAGE=en_US:en` and `LC_CTYPE=C.UTF-8`.
`LC_CTYPE=C.UTF-8` comes from the Mac: the `SetEnv` line of the `debian-lab` shortcut ([Mac, section 5](mac.md#5-ssh-keys-and-shortcuts)).

## 5. Rescue: the serial console

In UTM, the VM's window is its serial console (`ttyAMA0`): it works even when SSH or the network is broken, and asks for `victor`'s password.
GRUB access recovery was rehearsed on 2026-11-06; its runbook comes with the next lab session.

## Next

In this order, at the next lab session:

1. Recover access through GRUB and the serial console, and write it down here; the new password goes straight into the Passwords app.
2. Catch up with the VPS: upgrade to Debian 13.8, install and check `unattended-upgrades`.
3. Coloured `[LAB]` prompt, like `[PROD]` on the VPS ([VPS, section 6.1](vps.md#61-coloured-prod-prompt)).
4. First Ansible brick, always `--check --diff` before applying.
