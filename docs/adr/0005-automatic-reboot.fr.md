[English](0005-automatic-reboot.md) · **Français**

# ADR-0005 — Redémarrage automatique après les mises à jour qui l'exigent

- **Date :** 2026-12-08
- **Statut :** Acceptée

## Contexte

Le VPS installe seul ses mises à jour de sécurité avec `unattended-upgrades`.
Le 2026-11-23, il a installé un nouveau noyau (6.12.118), mais le serveur a continué à faire tourner l'ancien (6.12.117) jusqu'à un redémarrage manuel le 2026-12-05.
Par défaut, `unattended-upgrades` ne redémarre jamais la machine : `Automatic-Reboot` vaut `false`, donc un correctif du noyau ne devient actif que si quelqu'un pense à redémarrer.

## Options

| Option | Correctifs actifs | Coupure | Effort |
|---|---|---|---|
| A. Redémarrage manuel quand `/var/run/reboot-required` apparaît | Quand j'y pense (12 jours cette fois) | Quand je choisis | Repose sur la mémoire |
| **B. Redémarrage automatique à heure fixe la nuit, seulement si nécessaire** ✅ | En moins d'un jour | Environ une minute, vers 04:00 UTC | Un fichier de configuration |
| C. Alerte (Prometheus et Grafana), puis redémarrage manuel | Quand je lis l'alerte | Quand je choisis | Demande la pile d'observabilité (plus tard) |

Sources :

- Options et valeurs par défaut d'`unattended-upgrades` : <https://github.com/mvo5/unattended-upgrades>
- Ordre de lecture des fichiers de configuration d'APT : <https://manpages.debian.org/apt.conf>

## Décision

Option B, dans un fichier local que le paquet de Debian n'écrase jamais : `/etc/apt/apt.conf.d/52unattended-upgrades-local`.

```text
// Orchestra (ADR-0005): reboot automatically when an update needs it
Unattended-Upgrade::Automatic-Reboot "true";
// at 04:00 server time (UTC), not right after the upgrade
Unattended-Upgrade::Automatic-Reboot-Time "04:00";
```

Le fichier `50unattended-upgrades` de Debian reste intact : APT lit les fichiers de `apt.conf.d` dans l'ordre alphabétique, donc `52…` est lu après `50…` et ses valeurs l'emportent.

```mermaid
flowchart LR
    T["minuteur apt-daily-upgrade<br/>(vers 06:00 UTC)"] --> U["unattended-upgrades<br/>installe les mises à jour"]
    U --> Q{"/var/run/reboot-required ?"}
    Q -- non --> K["continue de tourner"]
    Q -- oui --> R["redémarre à 04:00 UTC<br/>(la nuit suivante)"]
    R --> D["docker et containerd<br/>démarrent au boot"]
```

Vérifié le 2026-12-08 : `apt-config dump | grep -i "Automatic-Reboot"` affiche les deux valeurs, et `systemctl is-enabled docker containerd` répond deux fois `enabled`.
Les commandes exactes sont dans le [runbook du VPS](../runbooks/vps.fr.md).

## Conséquences

- Positif : les correctifs du noyau et des bibliothèques deviennent actifs en moins d'un jour, sans que personne ait à y penser.
- Négatif : environ une minute de coupure certaines nuits ; une session encore ouverte à 04:00 est coupée (`Automatic-Reboot-WithUsers` reste `true`).
- Chaque service hébergé doit redémarrer seul : Docker activé au boot, et `restart: unless-stopped` pour chaque service Compose.
- Plus tard : une alerte quand un redémarrage est en attente ou n'a pas eu lieu (observabilité).
