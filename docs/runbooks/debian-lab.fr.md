[English](debian-lab.md) · **Français**

# Runbook — debian-lab (machine virtuelle Debian 13 sous UTM)

Mon serveur d'entraînement : une machine virtuelle Debian 13 dans UTM, sur le Mac, pour apprendre Linux et répéter chaque geste du VPS avant de le faire pour de vrai.
Ansible y tournera d'abord. Autres runbooks : [Mac](mac.fr.md) · [VPS](vps.fr.md) · [k12-lab](k12-lab.fr.md).

```mermaid
flowchart LR
    T["Terminal du Mac<br/>onglet orchestra"] -->|"ssh debian-lab<br/>clé seule"| VM["debian-lab<br/>192.168.64.3"]
    U["fenêtre d'UTM"] -->|"console série ttyAMA0<br/>secours, demande un mot de passe"| VM
```

## Conventions

- **Où :** "Mac" désigne mon onglet Terminal d'orchestra ; "VM" veut dire après `ssh debian-lab`.
- **Attendre l'invite** `victor@debian-lab:~$` avant de coller quoi que ce soit sur la VM.
- **La fenêtre d'UTM est la console de secours**, pas un Terminal : elle demande un identifiant et un mot de passe. Fausse note du 2026-12-09 : `ssh debian-lab` tapé là, comme nom d'utilisateur.
- **Chaque changement a sa vérification.** Pas de vérification, pas de changement.

## debian-lab et le VPS

Ce qui a été vérifié le 2026-12-09, côte à côte :

| | debian-lab | VPS |
| --- | --- | --- |
| Processeur | `aarch64` (Apple silicon) | `x86_64` |
| Debian | 13.7 | 13.8 |
| Noyau | 6.12.115 | 6.12.118 |
| Utilisateur | `victor`, dans le groupe `sudo` | `debian` |
| `/etc/ssh/sshd_config.d/` | `10-hardening.conf` seul | `10-hardening.conf` + `50-cloud-init.conf` d'OVHcloud |
| `unattended-upgrades` | pas installé | installé (section 4 du VPS) |
| Secours | console série d'UTM | console KVM d'OVHcloud |

Le labo est en retard sur le VPS. Pour répéter fidèlement, il doit d'abord le rattraper (voir "Ensuite").

## 0. La machine virtuelle et le premier accès

Créée dans UTM pendant le Sprint 0 (octobre 2026). Cette partie est plus ancienne que l'historique des commandes : seul le résultat est noté ici.

VM — vérifier :

```bash
cat /etc/debian_version
uname -m
ip -brief address show
getent passwd victor
groups
ssh-keygen -lf ~/.ssh/authorized_keys | awk '{print $1, $NF}'
```

Attendu : `13.7`, `aarch64`, `192.168.64.3/24` sur `enp0s1`, `victor:x:1000:1000:Victor Metral,,,:/home/victor:/bin/bash`, `sudo` parmi les groupes, et `256 (ED25519)` : une seule clé, de type ED25519.

- `192.168.64.3` est une adresse du réseau partagé d'UTM : la VM n'est joignable que depuis le Mac.
- La clé vient du Mac avec `ssh-copy-id`, comme pour le VPS ([VPS, section 0.1](vps.fr.md#01-envoyer-la-clé-publique)). Le raccourci `debian-lab` est dans le [runbook du Mac, section 5](mac.fr.md#5-ssh--clés-et-raccourcis).

## 1. Mettre le système à niveau

Fait pendant le Sprint 2 (novembre 2026), avant le VPS.

VM :

```bash
sudo apt update
sudo apt full-upgrade
sudo reboot
```

Mêmes gestes et mêmes vérifications que sur le VPS : [VPS, section 2](vps.fr.md#2-mettre-le-système-à-niveau-et-charger-le-nouveau-noyau).

## 2. Pare-feu (ufw)

Fait pendant le Sprint 2, **avant** SSH (sur le VPS, SSH est venu d'abord : les deux ordres marchent, à condition d'autoriser le port 22 avant `enable`).

VM :

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw enable
sudo ufw status verbose
```

Attendu : la même chose que sur le VPS ([VPS, section 3](vps.fr.md#3-pare-feu-ufw)) : `Status: active`, entrées refusées, `22/tcp ALLOW IN Anywhere` en IPv4 et en IPv6.

## 3. SSH : clé seule, pas de connexion root

Fait pendant le Sprint 2 : la répétition de la [section 1 du VPS](vps.fr.md#1-ssh--clé-seule-pas-de-connexion-root).

VM (le commentaire reste en français sur la VM) :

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

Ici, le fichier est seul dans `sshd_config.d/` : il n'y a pas de fichier cloud-init, donc le piège du `PasswordAuthentication yes` d'OVHcloud n'existe pas. Le fichier garde quand même le même nom, pour que la répétition corresponde au VPS.

VM — vérifier sans `sudo` :

```bash
ls /etc/ssh/sshd_config.d/
cat /etc/ssh/sshd_config.d/10-hardening.conf
```

Mac — une connexion sans la clé doit être refusée :

```bash
ssh -o PubkeyAuthentication=no debian-lab
```

Attendu : `10-hardening.conf` seul, les cinq lignes ci-dessus, puis `Permission denied (publickey).`

## 4. Réglages de langue

VM — vérifier :

```bash
locale | head -3
```

Attendu : `LANG=en_US.UTF-8`, `LANGUAGE=en_US:en` et `LC_CTYPE=C.UTF-8`.
`LC_CTYPE=C.UTF-8` vient du Mac : la ligne `SetEnv` du raccourci `debian-lab` ([Mac, section 5](mac.fr.md#5-ssh--clés-et-raccourcis)).

## 5. Secours : la console série

Dans UTM, la fenêtre de la VM est sa console série (`ttyAMA0`) : elle marche même quand SSH ou le réseau sont cassés, et demande le mot de passe de `victor`.
La récupération d'accès par GRUB a été répétée le 2026-11-06 ; son runbook viendra avec la prochaine séance de labo.

## Ensuite

Dans cet ordre, à la prochaine séance de labo :

1. Récupérer l'accès par GRUB et la console série, et l'écrire ici ; le nouveau mot de passe va directement dans l'app Mots de passe.
2. Rattraper le VPS : passer à Debian 13.8, installer et vérifier `unattended-upgrades`.
3. Invite `[LAB]` en couleur, comme `[PROD]` sur le VPS ([VPS, section 6.1](vps.fr.md#61-invite-prod-en-couleur)).
4. Première brique Ansible, toujours `--check --diff` avant d'appliquer.
