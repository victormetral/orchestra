[English](vps.md) · **Français**

# Runbook — VPS (vps-7307ed5b, Debian 13)

Chaque commande tapée sur le serveur finit ici, dans l'ordre où le serveur a été construit, avec une façon de la vérifier.
Le but : reconstruire ou réparer le VPS plus tard, sans aide, à partir d'un serveur vide.
Autres runbooks : [Mac](mac.fr.md) · [debian-lab](debian-lab.fr.md) · [k12-lab](k12-lab.fr.md).

```mermaid
flowchart LR
    A["0-3 · 18-19 nov.<br/>accès, SSH, mise à niveau, ufw"] --> B["4-6 · 19-23 nov.<br/>mises à jour, Docker, deploy"]
    B --> C["7-8 · 4-5 déc.<br/>snapshot, redémarrage"]
    C --> D["9-10 · 5-9 déc.<br/>DNS, Orchestra"]
    D --> E["11-12 · 11-29 déc.<br/>HTTPS, alertes d'expiration"]
```

## Conventions

- **Où :** "Mac" désigne mon onglet Terminal d'orchestra ; "VPS" veut dire après `ssh orchestra-vps`.
- **Attendre l'invite** `[PROD] debian@vps-7307ed5b:~$` avant de coller quoi que ce soit sur le VPS : une ligne collée trop tôt se perd, ou s'exécute sur le Mac.
- **Lire l'invite avant de taper.** Fausses notes de l'historique : `code …` et `cd ~/Developer/orchestra` tapés sur le VPS. Ce sont des commandes du Mac.
- **Chaque changement a sa vérification.** Pas de vérification, pas de changement.
- **Avant un changement risqué** (SSH, pare-feu, redémarrage, grosse mise à jour) : d'abord un snapshot (section 7), et une deuxième session SSH ouverte.
- Accès de secours si SSH est perdu : la console KVM de l'espace client OVHcloud.

## 0. Premier accès

Les tout premiers gestes après la livraison (le VPS a été commandé le 2026-11-18).
C'est la seule fois où un mot de passe passe par SSH.

```mermaid
flowchart LR
    K["Mac<br/>~/.ssh/id_ed25519.pub"] -->|"ssh-copy-id<br/>mot de passe, une fois"| A["VPS<br/>~/.ssh/authorized_keys"]
    C["Mac<br/>~/.ssh/config"] -->|"ssh orchestra-vps<br/>clé seule"| A
```

### 0.1 Envoyer la clé publique

La paire de clés `~/.ssh/id_ed25519` existait déjà sur le Mac. Sans elle, la créer d'abord avec `ssh-keygen -t ed25519`.

Mac :

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub debian@159.173.142.72
```

- La première connexion demande de faire confiance à la clé d'hôte du serveur : répondre `yes`.
- Puis le mot de passe donné par OVHcloud à la livraison.
- `ssh-copy-id` ajoute la clé publique à la fin de `~/.ssh/authorized_keys` sur le serveur ([ssh-copy-id](https://manpages.debian.org/trixie/openssh-client/ssh-copy-id.1.en.html)). Seul le fichier `.pub` quitte le Mac ; la clé privée, jamais.

### 0.2 Raccourci SSH

Mac — ajouter le bloc une seule fois (`>>` ajoute à la fin du fichier) :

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

Mac — vérifier :

```bash
grep -c '^Host orchestra-vps' ~/.ssh/config
ssh -G orchestra-vps | grep -E '^(hostname|user|identityfile|setenv) '
ssh orchestra-vps hostname
```

Attendu : `1` ; puis `hostname 159.173.142.72`, `user debian`, `identityfile ~/.ssh/id_ed25519` et `setenv LC_CTYPE=C.UTF-8` ; puis `vps-7307ed5b`.
`SetEnv` envoie à Debian un nom de langue qu'il connaît (`C.UTF-8`) ; tout le `~/.ssh/config` est dans le [runbook du Mac](mac.fr.md#5-ssh--clés-et-raccourcis).
`ssh -G` affiche la configuration que ssh utilisera vraiment, sans se connecter.
Si le bloc a été ajouté deux fois, ssh garde le premier ("the first obtained value for each directive is used", la première valeur obtenue pour chaque directive est utilisée, [ssh_config](https://man.openbsd.org/ssh_config)) : supprimer le doublon.

### 0.3 Un mot de passe pour la console de secours

SSH refusera les mots de passe (section 1), mais la console KVM de l'espace client OVHcloud en demande toujours un.

Mac — le générer directement dans le presse-papiers, puis le ranger dans l'app Mots de passe ("VPS debian") :

```bash
openssl rand -base64 18 | pbcopy
```

VPS — le coller avec `Cmd + V` quand il est demandé (rien ne s'affiche pendant la saisie) :

```bash
passwd
```

`passwd` demande d'abord le mot de passe actuel, puis deux fois le nouveau.

VPS — vérifier :

```bash
sudo passwd -S debian
```

Attendu : `debian P` suivi de la date du dernier changement (`P` = un mot de passe utilisable).

Fausse note de l'historique : `openssl rand -base64 18 | pbcopy` tapé sur le VPS donne `pbcopy: command not found`.
`pbcopy` n'existe que sur macOS : on génère sur le Mac, on colle sur le VPS.

## 1. SSH : clé seule, pas de connexion root

Fait le 2026-11-19.
Avant de commencer : une deuxième session SSH ouverte (Mac, nouvel onglet, `ssh orchestra-vps`) et la console KVM prête. Si les nouveaux réglages cassent SSH, la session ouverte fonctionne toujours.

```mermaid
flowchart LR
    A["10-hardening.conf (le nôtre)<br/>PasswordAuthentication no"] -->|"lu ensuite"| B["50-cloud-init.conf (OVHcloud)<br/>PasswordAuthentication yes<br/>ignoré"]
    B --> C["sshd -T<br/>passwordauthentication no"]
```

### 1.1 Regarder avant de changer

VPS :

```bash
ls /etc/ssh/sshd_config.d/
sudo cat /etc/ssh/sshd_config.d/*.conf
```

Attendu : `50-cloud-init.conf`, écrit par l'image d'OVHcloud, avec `PasswordAuthentication yes`.

### 1.2 Écrire notre fichier

VPS :

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf > /dev/null <<'EOF'
# Durcissement SSH : clé seule, root interdit
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
EOF
```

Le fichier `/etc/ssh/sshd_config` de Debian commence par `Include /etc/ssh/sshd_config.d/*.conf` : les fichiers sont lus dans l'ordre alphabétique, et sshd garde la première valeur obtenue ("for each keyword, the first obtained value will be used", pour chaque mot-clé, la première valeur obtenue est utilisée, [sshd_config](https://man.openbsd.org/sshd_config)).
`10-…` passe avant `50-…` : le nôtre l'emporte.

### 1.3 Tester, puis appliquer

VPS :

```bash
sudo sshd -t
sudo systemctl reload ssh
```

`sshd -t` (test) n'affiche rien quand la configuration est valide. `reload` (recharger) relit la configuration sans fermer les sessions ouvertes.

### 1.4 Vérifier

VPS :

```bash
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication) '
```

Attendu, quatre lignes : `permitrootlogin no`, `pubkeyauthentication yes`, `passwordauthentication no`, `kbdinteractiveauthentication no`.

Mac — un nouvel onglet ; une connexion sans la clé doit être refusée :

```bash
ssh -o PubkeyAuthentication=no orchestra-vps
echo "--- test 2 ---"
ssh orchestra-vps hostname
```

Attendu : `Permission denied (publickey).`, puis `vps-7307ed5b`.

**Le piège :** ne jamais renommer notre fichier en `60-…`, ni le supprimer. Le `PasswordAuthentication yes` d'OVHcloud s'appliquerait de nouveau, sans aucune erreur. Seul `sshd -T` dit la vérité.

## 2. Mettre le système à niveau et charger le nouveau noyau

Fait le 2026-11-19.

VPS :

```bash
sudo apt update
sudo apt full-upgrade
```

`full-upgrade` "will remove currently installed packages if this is needed to upgrade the system as a whole" (supprime des paquets installés si c'est nécessaire pour mettre à niveau le système dans son ensemble, [apt](https://manpages.debian.org/trixie/apt/apt.8.en.html)) : lire la liste avant de répondre `Y`.

VPS — un noyau plus récent attend-il ?

```bash
uname -r
ls /boot/vmlinuz-*
```

Une version plus récente dans `/boot` que `uname -r` veut dire qu'un redémarrage est nécessaire (la section 8 donne la version contrôlée, avec toutes ses vérifications) :

```bash
sudo reboot
```

Mac — après environ une minute :

```bash
ssh orchestra-vps
```

VPS — vérifier :

```bash
uname -r
```

Attendu : le noyau le plus récent de `/boot`. La connexion par clé seule de la section 1 a survécu au redémarrage.

## 3. Pare-feu (ufw)

Fait le 2026-11-19. Tout ce qui entre est refusé sauf SSH (port 22), en IPv4 et en IPv6.

```mermaid
flowchart LR
    I["Internet"] -->|"22/tcp"| S["sshd"]
    I -.->|"tout autre port"| X["refusé<br/>default deny incoming"]
```

VPS :

```bash
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw enable
```

**Autoriser le 22 avant `enable`** : sinon la session SSH peut tomber, la suivante est refusée, et il ne reste que la console KVM.
`enable` demande `Command may disrupt existing ssh connections. Proceed with operation (y|n)?` (la commande peut couper les connexions ssh en cours ; continuer ?) : répondre `y` ([ufw](https://dyn.manpages.debian.org/trixie/ufw/ufw.8.en.html)).

VPS — vérifier :

```bash
sudo ufw status verbose
```

Attendu : `Status: active`, `Default: deny (incoming), allow (outgoing), deny (routed)`, et `22/tcp ALLOW IN Anywhere`, une fois pour IPv4 et une fois avec `(v6)`.
Puis, depuis le Mac, une nouvelle connexion fonctionne toujours : `ssh orchestra-vps hostname`.

ufw ne protège pas les ports que Docker publie : voir la section 10.3.

## 4. Mises à jour de sécurité automatiques

### 4.1 Vérifier qu'elles sont actives (2026-11-19)

`unattended-upgrades` était déjà installé dans l'image Debian d'OVHcloud : rien à installer, seulement à vérifier.

VPS :

```bash
apt-cache policy unattended-upgrades | head -3
cat /etc/apt/apt.conf.d/20auto-upgrades
systemctl list-timers 'apt-daily*' --no-pager
sudo unattended-upgrade --dry-run --debug | tail -5
```

Attendu :

- `Installed: 2.12` : une version, pas `(none)`.
- `APT::Periodic::Update-Package-Lists "1";` et `APT::Periodic::Unattended-Upgrade "1";` : rafraîchir les listes de paquets et installer les mises à jour chaque jour ([unattended-upgrades](https://github.com/mvo5/unattended-upgrades)).
- Deux minuteries, chacune avec un prochain passage : `apt-daily.timer` (télécharge les listes) et `apt-daily-upgrade.timer` (installe).
- L'essai à blanc (`--dry-run` : rien n'est installé) se termine sans erreur.

Si `20auto-upgrades` manque, `sudo dpkg-reconfigure -plow unattended-upgrades` le crée : répondre "Oui".

### 4.2 Redémarrer automatiquement à 04:00 (ADR-0005)

Décision : [ADR-0005](../adr/0005-automatic-reboot.fr.md). Fait le 2026-12-08.

VPS — regarder les valeurs par défaut de Debian (toutes commentées par `//`, donc ce sont les valeurs par défaut qui s'appliquent : aucun redémarrage automatique) :

```bash
grep -n "Automatic-Reboot" /etc/apt/apt.conf.d/50unattended-upgrades
```

VPS — créer le fichier local (le fichier de Debian reste intact ; `52…` est lu après `50…`) :

```bash
sudo tee /etc/apt/apt.conf.d/52unattended-upgrades-local > /dev/null <<'EOF'
// Orchestra (ADR-0005): reboot automatically when an update needs it
Unattended-Upgrade::Automatic-Reboot "true";
// at 04:00 server time (UTC), not right after the upgrade
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
EOF
```

VPS — vérifier ce qu'APT lit vraiment, puis que les conteneurs pourront repartir après un redémarrage :

```bash
apt-config dump | grep -i "Automatic-Reboot"
systemctl is-enabled docker containerd
```

Attendu : `Automatic-Reboot "true";` et `Automatic-Reboot-Time "04:00";`, puis deux fois `enabled`.

## 5. Docker Engine

Fait le 2026-11-21 (Docker 29.10.0), depuis le dépôt apt officiel de Docker, comme le décrit [la documentation de Docker](https://docs.docker.com/engine/install/debian/).

```mermaid
flowchart LR
    K["docker.asc<br/>clé de signature de Docker"] --> S["docker.sources<br/>dépôt de Docker"]
    S --> U["apt update<br/>signatures vérifiées"]
    U --> I["apt install docker-ce …"]
    I --> D["dockerd + containerd<br/>socket root:docker"]
```

### 5.1 Retirer les paquets en conflit

VPS :

```bash
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-doc docker-buildx podman-docker containerd runc | cut -f1)
```

Sur un serveur neuf, aucun n'est installé : `dpkg` affiche `no packages found matching …` et rien n'est retiré.

### 5.2 Ajouter la clé et le dépôt de Docker

VPS :

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

VPS — le fichier du dépôt (coller tout le bloc d'un coup) :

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

`<<EOF` n'a pas de guillemets, et c'est voulu : le shell doit remplacer chaque `$(…)` par le nom de code de Debian et par l'architecture. Tous les autres blocs de ce runbook utilisent `<<'EOF'`, qui garde le texte tel quel.

Fausse note de l'historique : la ligne `EOF` de fermeture manquait. Le shell attend alors avec une invite `>` : taper `EOF`, puis Entrée.

VPS — vérifier :

```bash
ls -l /etc/apt/keyrings/docker.asc
cat /etc/apt/sources.list.d/docker.sources
```

Attendu : `-rw-r--r-- 1 root root` pour la clé (tout le monde peut la lire, seul root peut la changer), et `Suites: trixie`, `Architectures: amd64` dans le fichier.

### 5.3 Installer

VPS :

```bash
sudo apt update
apt-cache policy docker-ce
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

`apt-cache policy docker-ce` doit montrer une version candidate venant de `download.docker.com`. `Candidate: (none)` veut dire que le fichier du dépôt est faux.

### 5.4 Vérifier

VPS :

```bash
docker --version
docker compose version
systemctl status docker --no-pager
ls -l /var/run/docker.sock
sudo docker run --rm hello-world:linux
sudo docker image rm hello-world:linux
```

Attendu : `Docker version 29.10.0` (le 2026-11-21), une version de Compose (v5.8), `active (running)`, `srw-rw---- 1 root docker` pour la socket, puis `Hello from Docker!`.
L'image de test a une étiquette fixe (`hello-world:linux`), jamais `latest`, et elle est supprimée ensuite.

Fausse note de l'historique : `docker ps` sans `sudo` donne `permission denied`. C'est normal : la socket appartient au groupe `docker`, et `debian` reste en dehors (section 10).

## 6. Invite `[PROD]` et utilisateur `deploy`

### 6.1 Invite `[PROD]` en couleur

Un `[PROD]` rouge au début de chaque ligne : impossible de confondre le serveur avec le Mac.

VPS (coller tout le bloc d'un coup ; le commentaire reste en français sur le serveur) :

```bash
cp ~/.bashrc ~/.bashrc.bak
cat >> ~/.bashrc <<'EOF'
# Invite de production : [PROD] en rouge, utilisateur@machine en vert, dossier en bleu
PS1='\[\e[1;31m\][PROD]\[\e[0m\] \[\e[1;32m\]\u@\h\[\e[0m\]:\[\e[1;34m\]\w\[\e[0m\]\$ '
EOF
source ~/.bashrc
```

- `\e[1;31m` allume le rouge gras, `\e[0m` éteint les couleurs ; `\[` … `\]` disent à bash que ces codes ne prennent pas de place sur la ligne.
- `\u@\h:\w` = utilisateur, machine et dossier courant.

VPS — vérifier :

```bash
grep -n 'PS1=' ~/.bashrc
```

Attendu : trois lignes de Debian (vers les lignes 60, 62 et 69), puis la nôtre à la fin du fichier.
Bash lit `.bashrc` de haut en bas, donc le dernier `PS1=` l'emporte : l'inverse de sshd, qui garde la première valeur (section 1).
L'invite devient `[PROD] debian@vps-7307ed5b:~$`, avec `[PROD]` en rouge. Pour revenir en arrière : `cp ~/.bashrc.bak ~/.bashrc`.

### 6.2 Utilisateur `deploy` sans aucun droit

Décision : [ADR-0004](../adr/0004-orchestra-hosts-financepilot.fr.md) (une clé SSH limitée à un seul script de déploiement). Fait le 2026-11-23.
L'utilisateur existe sans aucun droit ; sa clé et le script viendront avec le déploiement de FinancePilot.

VPS :

```bash
sudo adduser --disabled-password --comment "Deploy user for GitHub Actions" deploy
```

`--disabled-password` : aucun mot de passe, donc jamais de connexion par mot de passe. `--comment` remplit le champ de description.

VPS — vérifier :

```bash
id deploy
sudo passwd -S deploy
sudo -l -U deploy
```

Attendu :

- `uid=1001(deploy) gid=1001(deploy) groups=1001(deploy),100(users)` : ni `sudo` ni `docker`. `users` est le groupe commun des comptes ordinaires et ne donne aucun droit.
- `deploy L 2026-11-23 …` : `L` = verrouillé, aucun mot de passe utilisable.
- `User deploy is not allowed to run sudo on vps-7307ed5b.`

## 7. Snapshot avant un changement risqué

Le premier le 2026-12-04 (`socle-durci-2026-12-04`).

VPS — l'agent invité QEMU doit tourner : OVHcloud s'en sert pour "préparer le système de fichiers" avant un snapshot à chaud ([OVHcloud](https://docs.ovhcloud.com/fr/guides/bare-metal-cloud/virtual-private-servers/using-snapshots-on-a-vps)).

```bash
systemctl is-active qemu-guest-agent
```

Attendu : `active`.

Console OVHcloud :

1. ☰ → "Univers produit" → "Bare Metal Cloud" → "Serveurs privés virtuels (VPS)" → `vps-7307ed5b.vps.ovh.net`.
2. Onglet "Vue d'ensemble" → section "Sauvegarde" → ligne "Snapshot" → "⋯" → "Prendre un Snapshot".
3. Description : `<sujet>-AAAA-MM-JJ` (par exemple `socle-durci-2026-12-04`), puis "Confirmer".
4. Vérification : après quelques minutes, la ligne "Snapshot" affiche la date.

Un seul snapshot existe à la fois : un nouveau remplace le précédent.
Ne jamais cliquer sur "Restaurer" sans le vouloir vraiment : cela efface l'état actuel du serveur.

## 8. Redémarrages

### 8.1 Un redémarrage est-il en attente ?

VPS :

```bash
ls -l /var/run/reboot-required*
uname -r
ls /boot/vmlinuz-*
uptime -p
```

- `reboot-required` existe → un redémarrage est en attente ; `reboot-required.pkgs` liste les paquets qui l'ont demandé.
- `uname -r` donne le noyau en marche ; `/boot` contient les noyaux installés. Un noyau plus récent dans `/boot` attend un redémarrage.
- `uptime -p` indique depuis combien de temps le serveur tourne.

### 8.2 Redémarrage manuel contrôlé

Fait le 2026-12-05 (noyau 6.12.118).

```mermaid
flowchart LR
    C["vérifications<br/>sshd -t · ufw status"] --> R["sudo systemctl reboot"]
    R --> W["attendre environ 1 min"]
    W --> S["ssh orchestra-vps"]
    S --> V["uname -r · drapeau disparu · uptime"]
```

VPS — s'assurer que SSH reviendra :

```bash
sudo sshd -t
sudo ufw status
```

Attendu : `sshd -t` n'affiche rien ; ufw est `active` et autorise `22/tcp` (IPv4 et IPv6).

VPS — redémarrer (la session SSH se ferme, l'invite du Mac revient) :

```bash
sudo systemctl reboot
```

Mac — après environ une minute (si `Connection refused`, attendre 30 secondes et recommencer) :

```bash
ssh orchestra-vps
```

VPS — vérifier :

```bash
uname -r
ls -l /var/run/reboot-required*
uptime -p
```

Attendu : le noyau le plus récent, `No such file or directory` pour le drapeau (`/var/run` vit en mémoire), et quelques minutes de fonctionnement.

## 9. DNS

Enregistrements et vérifications : [docs/dns.fr.md](../dns.fr.md).

### 9.1 Ajouter un sous-domaine qui pointe vers le VPS

Fait pour `financepilot` le 2026-12-08. Sur le VPS, une seule commande en lecture seule, pour lire ses adresses.

VPS — les adresses à copier (l'IPv4 et l'IPv6 globale de l'interface publique) :

```bash
ip -brief address show
```

Console OVHcloud :

1. "Domaines & DNS" → `victormetral.dev` → onglet "Zone DNS".
2. "+ Créer un enregistrement" → "Mode simple" → type "A", sous-domaine `financepilot`, cible `159.173.142.72`, TTL "Par défaut".
3. Vérifier l'aperçu (`financepilot.victormetral.dev. IN A 159.173.142.72`), puis "Ajouter".
4. Recommencer avec le type "AAAA" et la cible `2001:41d0:305:2100::1:9c19` (la coller, ne jamais la taper).
5. Vérification : le compteur sous le tableau augmente de deux.

Mac — vérifier (remplacer `financepilot` par le nouveau nom) :

```bash
dig +short financepilot.victormetral.dev A @dns17.ovh.net
echo "--- test 2 ---"
dig +short financepilot.victormetral.dev AAAA @dns17.ovh.net
echo "--- test 3 ---"
dig +short financepilot.victormetral.dev @1.1.1.1
```

Attendu : l'adresse IPv4, l'adresse IPv6, puis de nouveau l'adresse IPv4 vue par un résolveur public.
Si la dernière réponse est vide, quelqu'un a demandé le nom avant sa création : attendre 60 secondes (cache négatif) et relancer.

Jamais de CNAME pour un nom qui portera aussi des enregistrements TXT (les services d'e-mail en demandent).
Ne jamais cliquer sur "Restaurer" dans l'historique de zone : cela ramène une ancienne zone et supprime les enregistrements plus récents.

## 10. Déployer Orchestra sur le VPS

Fait le 2026-12-09. Orchestra tourne depuis `/srv/orchestra`, qui appartient à `debian`.
Nginx n'est publié que sur `127.0.0.1:8080` : rien n'était joignable depuis Internet à cette étape (ports 80/443 et HTTPS : section 11).

```mermaid
flowchart LR
    B["navigateur du Mac<br/>localhost:18080"] --> T["tunnel ssh -L<br/>port 22, chiffré"]
    T --> N["VPS 127.0.0.1:8080<br/>nginx"]
    N --> K["uptime-kuma :3001<br/>SQLite dans un volume"]
```

Choix :

- **`/srv/orchestra`** : `/srv` contient les "données propres au site, servies par ce système" ([FHS 3.0](https://specifications.freedesktop.org/fhs/latest/srv.html)), et la distribution n'y touche pas. FinancePilot aura son voisin, `/srv/financepilot`, qui appartiendra à `deploy`.
- **`debian` reste hors du groupe `docker`** : ce groupe "donne des privilèges de niveau root" ([Docker](https://docs.docker.com/engine/install/linux-postinstall/)). Chaque commande Docker passe par `sudo`.
- **SQLite pour Uptime Kuma** : un seul fichier dans le volume, presque pas de mémoire, un seul fichier à sauvegarder. MariaDB vise les installations à des centaines de sondes ([linuxiac](https://linuxiac.com/uptime-kuma-2-0-arrives-with-mariadb-support-modern-ui-refresh/)) ; passer ensuite de SQLite à MariaDB n'est pas pris en charge ([wiki d'Uptime Kuma](https://github.com/louislam/uptime-kuma/wiki/Migration-From-v1-To-v2)).

### 10.1 Vérifier le serveur (lecture seule)

VPS :

```bash
groups
docker compose version
ls -ld /opt /srv
git --version
```

Attendu : `debian` seulement (pas de groupe `docker`), une version de Compose (v5.8.0 le 2026-12-09), `/srv` qui appartient à root et vide, et une version de Git (2.47.3).

### 10.2 Récupérer le code

VPS :

```bash
sudo mkdir /srv/orchestra
sudo chown debian:debian /srv/orchestra
git clone https://github.com/victormetral/orchestra.git /srv/orchestra
ls -la /srv/orchestra
```

Attendu : chaque fichier appartient à `debian`. Le dépôt est public : le serveur le lit en HTTPS, sans aucun secret.
Jamais `sudo git clone` : les fichiers appartiendraient à root et chaque `git pull` demanderait `sudo`.

### 10.3 Lancer la pile

VPS :

```bash
cd /srv/orchestra
sudo docker compose up -d
sudo docker compose ps
sudo ss -tlnp | grep 8080
```

Attendu : deux conteneurs `Up`, et le port 8080 en écoute sur `127.0.0.1` seulement (`docker-proxy`).
Docker écrit ses propres règles de pare-feu et passe devant ufw pour les ports publiés ([Docker](https://docs.docker.com/engine/network/packet-filtering-firewalls/)) : c'est le préfixe `127.0.0.1:` du `compose.yaml` qui garde le port privé, pas ufw.

### 10.4 Ouvrir Uptime Kuma depuis le Mac (tunnel SSH)

Mac — dans un onglet à part ; le tunnel reste ouvert jusqu'à `Ctrl + C` :

```bash
ssh -N -L 18080:127.0.0.1:8080 orchestra-vps
```

Puis ouvrir <http://localhost:18080>.
Le port 18080 sur le Mac, car 8080 est l'Orchestra local et 8081 le front local de FinancePilot : `bind [127.0.0.1]:8081: Address already in use` veut dire que le port est pris.

### 10.5 Premier démarrage d'Uptime Kuma (une seule fois)

Seulement à travers le tunnel : le premier visiteur crée le compte administrateur.

1. Base de données : **SQLite**, puis "Continuer".
2. Compte administrateur : sur le Mac, `openssl rand -base64 18 | pbcopy`, coller le mot de passe deux fois, puis le ranger dans l'app Mots de passe ("Uptime Kuma VPS"). Il ne s'affiche jamais à l'écran.
3. Vérification : un tableau de bord vide (l'Uptime Kuma local a déjà ses sondes).

## 11. HTTPS : ports 80/443 et site public

Ports ouverts le 2026-12-11 ; HTTPS en service le 2026-12-29 ([ADR-0007](../adr/0007-https-acme-pebble.fr.md)).
Le module ACME de Nginx demande lui-même les certificats à Let's Encrypt (défi HTTP-01 sur le port 80) et les renouvelle seul ; l'état (clé du compte, certificats) vit dans le volume nommé `acme-state`.

```mermaid
flowchart LR
    I["Internet"] -->|"80/tcp"| N["nginx<br/>301 vers HTTPS<br/>+ défis ACME"]
    I -->|"443/tcp"| N
    LE["Let's Encrypt"] -->|"HTTP-01 : GET /.well-known/acme-challenge/"| N
    N -->|"certificats"| V[("volume acme-state")]
    B["Mac<br/>tunnel localhost:18080"] -->|"127.0.0.1:8080"| N
```

Ordre suivi : répétition avec Pebble sur le Mac → Let's Encrypt **pré-production** (*staging*) sur le VPS → Let's Encrypt **production**.
Les navigateurs ne font pas confiance aux certificats de pré-production, mais elle pardonne les erreurs : la production limite les validations ratées et les certificats par nom ([limites de Let's Encrypt](https://letsencrypt.org/docs/rate-limits/)).

### 11.1 Ouvrir les ports 80 et 443 (2026-12-11)

VPS :

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status verbose
```

Attendu : `80/tcp` et `443/tcp` en `ALLOW IN Anywhere`, chacun une seconde fois avec `(v6)`, à côté de `22/tcp`.

Mac — vérification depuis l'extérieur, avant qu'un service écoute :

```bash
nc -vz -G 5 victormetral.dev 80
echo "--- test 2 ---"
nc -vz -G 5 victormetral.dev 443
```

Attendu : `Connection refused` (connexion refusée) pour les deux : le pare-feu laisse passer le paquet et personne ne répond encore.
Un port encore fermé par ufw donne `timed out` (délai dépassé) à la place.

Docker publie ses ports par ses propres règles de pare-feu, avant ufw (section 10.3) : pour les conteneurs Docker, ces deux règles ufw ne font qu'écrire l'intention ; elles comptent pour un service lancé hors de Docker.

### 11.2 Laisser Compose ajouter seul le fichier du VPS

Décidé le 2026-12-29 : un fichier `.env` dans `/srv/orchestra` fixe `COMPOSE_FILE`, pour que chaque commande `docker compose` lise les deux fichiers sans `-f compose.yaml -f compose.prod.yaml`.
Il est ignoré par Git (`.gitignore`), ne contient aucun secret, et Compose le lit dans le dossier du projet, même sous `sudo`.
Un `export COMPOSE_FILE=…` dans le shell ne survivrait pas à `sudo`, qui remet l'environnement à zéro.

VPS :

```bash
cd /srv/orchestra
echo "COMPOSE_FILE=compose.yaml:compose.prod.yaml" > .env
ls -l .env
```

Attendu : un fichier de 44 octets, qui appartient à `debian`.
Le séparateur entre les deux fichiers est `:` sous Linux ([Docker](https://docs.docker.com/compose/how-tos/environment-variables/envvars/#compose_file)).

### 11.3 Démarrer avec la pré-production de Let's Encrypt

Après la PR #23, `compose.prod.yaml` montait `proxy/acme/letsencrypt-staging.conf` comme émetteur.

VPS :

```bash
cd /srv/orchestra
git pull
sudo docker compose up -d
sudo docker compose logs --tail=30 nginx
sudo ss -tlnp | grep -E ':(80|443) '
```

Attendu : aucune ligne `[emerg]` ou `error` dans les journaux, et les ports 80 et 443 à l'écoute en IPv4 et en IPv6 (`docker-proxy`).

Fausse note : `grep :80` sans l'espace attrapait aussi `127.0.0.1:8080`. L'espace après le numéro de port ne garde que 80 et 443.

Mac — vérification (attendre une vingtaine de secondes après `up -d`) :

```bash
curl -sSI http://victormetral.dev
echo "--- test 2 ---"
curl -sS https://victormetral.dev
echo "--- test 3 ---"
openssl s_client -connect victormetral.dev:443 -servername victormetral.dev </dev/null 2>/dev/null | openssl x509 -noout -issuer -dates
```

Attendu le 2026-12-29 :

- `HTTP/1.1 301 Moved Permanently` (déplacé définitivement) et `Location: https://victormetral.dev/` ;
- `curl: (60) SSL certificate problem: unable to get local issuer certificate` (impossible d'obtenir le certificat de l'émetteur local) : normal, la racine de pré-production n'est pas reconnue, et on ne coupe jamais la vérification TLS pour passer outre ;
- émetteur `(STAGING) Baloney Bulgur YE2` (`(STAGING) Artificial Amaranth YE1` pour `financepilot`), valable 64 jours, du 2026-12-29 au 2027-03-03.

Fausse note : un test lancé quelques secondes trop tôt a répondu `tlsv1 alert internal error` (alerte TLS : erreur interne) : le certificat n'était pas encore émis. Attendre, puis relancer.

### 11.4 Passer à la production de Let's Encrypt

Une ligne change dans `compose.prod.yaml` : le fichier d'émetteur monté sur `/etc/nginx/conf.d/issuer.conf` devient `proxy/acme/letsencrypt.conf` (PR #24).
Pré-production et production gardent chacune leur dossier d'état dans le volume : la production démarre avec un nouveau compte et de nouveaux certificats.

VPS :

```bash
cd /srv/orchestra
git pull
sudo docker compose up -d
sudo docker compose logs --tail=30 nginx
```

Attendu : `git pull` apporte `compose.prod.yaml`, `up -d` ne recrée que `nginx` (`uptime-kuma` reste `Running`), aucune ligne `[emerg]` ou `error`.

Mac — vérification :

```bash
curl -sS https://victormetral.dev
echo "--- test 2 ---"
curl -sS https://www.victormetral.dev
echo "--- test 3 ---"
curl -sS https://financepilot.victormetral.dev
echo "--- test 4 ---"
openssl s_client -connect victormetral.dev:443 -servername victormetral.dev </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -dates
```

Attendu le 2026-12-29 : `Orchestra`, `Orchestra`, `FinancePilot: coming soon` (bientôt disponible), puis `issuer= /C=US/O=Let's Encrypt/CN=YE1`, `subject= /CN=victormetral.dev`, `notBefore=Dec 29 13:29:17 2026 GMT` et `notAfter=Mar 29 13:29:16 2027 GMT` (90 jours ; l'`openssl` du Mac est LibreSSL, d'où le format `/C=…/O=…`).

### 11.5 Ce que montrent ensuite les journaux

- Quelques secondes après l'émission, des robots visitent les nouveaux noms : les certificats sont publiés dans les journaux publics de Certificate Transparency (transparence des certificats), que les scanners lisent.
- Les lignes `400` sur le port 80 sont des octets TLS envoyés au port HTTP en clair : du bruit, pas une attaque contre Orchestra.
- Tout client arrivé en IPv6 apparaît comme `172.18.0.1` : `docker-proxy` relaie les connexions IPv6 depuis le réseau Docker et masque la vraie adresse. À corriger avant fail2ban (section 13), qui a besoin des vraies adresses.

## 12. Alertes d'expiration des certificats par e-mail

Fait le 2026-12-29. Let's Encrypt n'envoie plus d'e-mails d'expiration : Uptime Kuma est la seule alarme si un renouvellement échoue.

```mermaid
flowchart LR
    U["VPS · Uptime Kuma<br/>2 sondes HTTPS"] -->|"SMTP 587, STARTTLS<br/>clé SMTP"| R["Brevo<br/>smtp-relay.brevo.com"]
    R -->|"signé DKIM<br/>alerts.victormetral.dev"| G["Gmail"]
    G -.->|"vérifie DKIM et DMARC"| D["DNS<br/>docs/dns.fr.md"]
```

Choix :

- **L'e-mail par Brevo**, pas Gmail avec un mot de passe d'application : une clé SMTP de Brevo ne sait qu'envoyer, alors qu'un mot de passe d'application Google ouvre tout le compte Google. Brevo est aussi le service d'e-mail prévu pour FinancePilot.
- **Domaine d'envoi `alerts.victormetral.dev`** : le domaine principal garde intacts les enregistrements de courrier d'OVHcloud, et les alertes gardent leur propre réputation. FinancePilot aura son propre sous-domaine.
- **Enregistrements ajoutés à la main**, pas par la configuration automatique de Brevo : celle-ci donnerait à Brevo le droit d'écrire dans toute la zone, y compris les enregistrements qui pointent vers le VPS.

### 12.1 Brevo : compte, domaine, clé

Console de Brevo :

1. Offre gratuite, sans carte bancaire ; cookies refusés ; e-mails promotionnels de Brevo refusés.
2. "Expéditeurs, domaines et IP dédiées" → "Domaines" → "Ajouter un domaine" : `alerts.victormetral.dev` ; sous-domaine de marque sauté (aucun lien dans les alertes) ; "Enregistrements DNS individuels" + "Manuelle".
3. Ajouter dans la zone OVHcloud les quatre enregistrements affichés par Brevo ([docs/dns.fr.md](../dns.fr.md)), puis "Vérifier les enregistrements" (quatre lignes vertes) et "Authentifier le domaine".
4. "SMTP et API" → "Générer une clé SMTP", nommée `uptime-kuma-vps`, sans date d'expiration : une clé expirée couperait les alertes sans prévenir. La clé va directement dans l'app Mots de passe ("Brevo SMTP — uptime-kuma-vps"), jamais sur un écran partagé ni dans un chat.
5. "Sécurité" → "IPs autorisées" : `159.173.142.72` et `2001:41d0:305:2100::1:9c19`. Brevo bloque ensuite les clés SMTP et API utilisées depuis toute autre adresse.

En sortant, Docker remplace l'adresse du conteneur (`172.18.x.x`) par celle du VPS (NAT, traduction d'adresse) : Brevo voit `159.173.142.72`.
Le Mac ne peut pas envoyer avec cette clé : les tests passent par Uptime Kuma.

### 12.2 Uptime Kuma : notification et sondes

Par le tunnel (section 10.4), "Paramètres" → "Notifications" → "Créer une notification" :

| Champ | Valeur |
|---|---|
| Type | Courriel (SMTP) |
| Nom | `Brevo - alertes Orchestra` |
| Hôte / port | `smtp-relay.brevo.com` / `587` |
| Sécurité | "Aucun / STARTTLS (25, 587)" ; "Ignorer les erreurs TLS" décoché |
| Nom d'utilisateur | l'identifiant SMTP affiché sur la page "SMTP et API" de Brevo |
| Mot de passe | la clé SMTP, collée depuis l'app Mots de passe |
| Depuis l'adresse | `"Orchestra" <uptime@alerts.victormetral.dev>` |
| Vers l'adresse | mon adresse Gmail |
| Activé par défaut | coché : chaque nouvelle sonde l'utilise |

D'abord "Tester", puis "Sauvegarder".
Les seuils d'expiration sont dans "Paramètres" → "Notifications" → "Expiration du certificat TLS" : 7, 14 et 21 jours, les valeurs par défaut d'Uptime Kuma.

Sondes ("Ajouter une nouvelle sonde"), type HTTP(s), toutes les 60 secondes :

- `Orchestra - victormetral.dev` : `https://victormetral.dev` ;
- `FinancePilot - page d'attente` : `https://financepilot.victormetral.dev` ;
- pour les deux : "Notification d'expiration du certificat" cochée, "Notification d'expiration du nom de domaine" laissée cochée (par défaut), "Ignorer les erreurs liées au certificat SSL/TLS" décochée.

Attendu le 2026-12-29 : les deux `En ligne`, `200 - OK`, expiration du certificat le 2027-03-29 (89 jours), expiration du domaine le 2027-11-23.

### 12.3 Vérifier l'e-mail lui-même

L'e-mail de test est arrivé dans la boîte de réception, pas dans les indésirables. Gmail → `⋮` → "Afficher l'original" :

- `SPF : PASS` avec l'adresse d'envoi de Brevo : SPF vérifie l'adresse de retour, qui appartient à Brevo ;
- `DKIM : 'PASS' avec le domaine alerts.victormetral.dev` : la signature correspond à la clé publiée dans le DNS ;
- `DMARC : 'PASS'` : le domaine de la signature est celui de l'expéditeur visible, ce qu'exige DMARC.

Limite : Uptime Kuma tourne sur le VPS qu'il surveille. Si tout le VPS tombe, personne n'est prévenu ; la disponibilité demandera une sonde extérieure (observabilité, Sprint 6).

## Ensuite

Écrit pas à pas, au fil du travail :

- Section 13 : fail2ban, après avoir donné à Docker les vraies adresses IPv6 des clients
