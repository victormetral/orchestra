[English](vps.md) · **Français**

# Runbook — VPS (vps-7307ed5b, Debian 13)

Chaque commande tapée sur le serveur finit ici, dans l'ordre, avec une façon de la vérifier.
Le but : reconstruire ou réparer le VPS plus tard, sans aide.

## Conventions

- **Où :** "Mac" désigne mon onglet Terminal d'orchestra ; "VPS" veut dire après `ssh orchestra-vps`.
- **Attendre l'invite** `[PROD] debian@vps-7307ed5b:~$` avant de coller quoi que ce soit sur le VPS : une ligne collée trop tôt se perd, ou s'exécute sur le Mac.
- **Chaque changement a sa vérification.** Pas de vérification, pas de changement.
- **Avant un changement risqué** (SSH, pare-feu, redémarrage, grosse mise à jour) : d'abord un snapshot (section 1), et une deuxième session SSH ouverte.
- Accès de secours si SSH est perdu : la console KVM de l'espace client OVHcloud.

## 1. Snapshot avant un changement risqué

Console OVHcloud :

1. ☰ → "Univers produit" → "Bare Metal Cloud" → "Serveurs privés virtuels (VPS)" → `vps-7307ed5b.vps.ovh.net`.
2. Onglet "Vue d'ensemble" → section "Sauvegarde" → ligne "Snapshot" → "⋯" → "Prendre un Snapshot".
3. Description : `<sujet>-AAAA-MM-JJ` (par exemple `socle-durci-2026-12-04`), puis "Confirmer".
4. Vérification : après quelques minutes, la ligne "Snapshot" affiche la date.

Un seul snapshot existe à la fois : un nouveau remplace le précédent.
Ne jamais cliquer sur "Restaurer" sans le vouloir vraiment : cela efface l'état actuel du serveur.

## 2. Mises à jour et redémarrage automatiques (ADR-0005)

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

## 3. Un redémarrage est-il en attente ?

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

## 4. Redémarrage manuel contrôlé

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

## 5. DNS

Enregistrements et vérifications : [docs/dns.fr.md](../dns.fr.md).

### 5.1 Ajouter un sous-domaine qui pointe vers le VPS

Fait pour `financepilot` le 2026-12-08. Rien n'est tapé sur le VPS.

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

## 6. Déployer Orchestra sur le VPS

Fait le 2026-12-09. Orchestra tourne depuis `/srv/orchestra`, qui appartient à `debian`.
Nginx n'est publié que sur `127.0.0.1:8080` : rien n'est encore joignable depuis Internet (les ports 80/443 et HTTPS viennent ensuite).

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

### 6.1 Vérifier le serveur (lecture seule)

VPS :

```bash
groups
docker compose version
ls -ld /opt /srv
git --version
```

Attendu : `debian` seulement (pas de groupe `docker`), une version de Compose (v5.8.0 le 2026-12-09), `/srv` qui appartient à root et vide, et une version de Git (2.47.3).

### 6.2 Récupérer le code

VPS :

```bash
sudo mkdir /srv/orchestra
sudo chown debian:debian /srv/orchestra
git clone https://github.com/victormetral/orchestra.git /srv/orchestra
ls -la /srv/orchestra
```

Attendu : chaque fichier appartient à `debian`. Le dépôt est public : le serveur le lit en HTTPS, sans aucun secret.
Jamais `sudo git clone` : les fichiers appartiendraient à root et chaque `git pull` demanderait `sudo`.

### 6.3 Lancer la pile

VPS :

```bash
cd /srv/orchestra
sudo docker compose up -d
sudo docker compose ps
sudo ss -tlnp | grep 8080
```

Attendu : deux conteneurs `Up`, et le port 8080 en écoute sur `127.0.0.1` seulement (`docker-proxy`).
Docker écrit ses propres règles de pare-feu et passe devant ufw pour les ports publiés ([Docker](https://docs.docker.com/engine/network/packet-filtering-firewalls/)) : c'est le préfixe `127.0.0.1:` du `compose.yaml` qui garde le port privé, pas ufw.

### 6.4 Ouvrir Uptime Kuma depuis le Mac (tunnel SSH)

Mac — dans un onglet à part ; le tunnel reste ouvert jusqu'à `Ctrl + C` :

```bash
ssh -N -L 18080:127.0.0.1:8080 orchestra-vps
```

Puis ouvrir <http://localhost:18080>.
Le port 18080 sur le Mac, car 8080 est l'Orchestra local et 8081 le front local de FinancePilot : `bind [127.0.0.1]:8081: Address already in use` veut dire que le port est pris.

### 6.5 Premier démarrage d'Uptime Kuma (une seule fois)

Seulement à travers le tunnel : le premier visiteur crée le compte administrateur.

1. Base de données : **SQLite**, puis "Continuer".
2. Compte administrateur : sur le Mac, `openssl rand -base64 18 | pbcopy`, coller le mot de passe deux fois, puis le ranger dans l'app Mots de passe ("Uptime Kuma VPS"). Il ne s'affiche jamais à l'écran.
3. Vérification : un tableau de bord vide (l'Uptime Kuma local a déjà ses sondes).

## À écrire (rattrapage du travail déjà fait)

Des commandes en lecture seule relèveront d'abord la configuration réelle, puis chaque partie aura sa section :

- Accès SSH par clé, mot de passe et connexion root interdits
- Pare-feu (ufw)
- Installation d'`unattended-upgrades`
- Docker Engine depuis le dépôt officiel de Docker
- Utilisateur `deploy` (ADR-0004)
- Invite `[PROD]` en couleur
