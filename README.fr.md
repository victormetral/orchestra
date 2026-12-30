[English](README.md) · **Français**

# 🎼 Orchestra

**Ma plateforme de production personnelle** — un petit cloud que je construis, fais tourner et sécurise moi-même, pas à pas, pour héberger et surveiller mes propres applications.

> De pianiste concertiste à ingénieur plateforme : après des années à jouer avec un orchestre, j'apprends maintenant à *orchestrer* des services.

![Statut](https://img.shields.io/badge/status-phase%201%20in%20progress-blue)

## Pourquoi ce projet

Mes autres projets montrent que je sais **construire** des applications.
Orchestra montre que je sais **les faire tourner en production** : les déployer automatiquement, les surveiller, les sécuriser, et rétablir le service quand quelque chose casse.

Il grandit avec mon parcours vers la cybersécurité et l'ingénierie de l'IA (OpenClassrooms : technicien informatique, puis administrateur systèmes, réseaux et cybersécurité, puis Master Sécurité des Systèmes d'Information), une petite étape documentée à la fois.

## Environnements

| Étape | Où | Objectif | Statut |
|---|---|---|---|
| 1 | **Local** (macOS, Docker Desktop) | Construire et tester la pile sans risque, sans frais | 🔵 En cours |
| — | **Labo Linux** (VM Debian 13 sous UTM, accessible en SSH) | Répéter l'administration système avant le VPS | ✅ Prêt |
| — | **Labo Windows** (mini PC k12-lab, Windows 11 Pro, accessible par Tailscale) | Labos Windows Server, Active Directory et réseau sur x86-64 | 🔵 En cours |
| 2 | **VPS** (OVHcloud VPS-1, Debian 13) | Vrai domaine ([DNS](docs/dns.fr.md)), HTTPS, SSH, durcissement du serveur | 🔵 En cours |
| 3 | **AWS** | Infrastructure décrite en code avec Terraform, alertes de budget | ⏳ Prévu |

## Feuille de route

| Phase | Thème | Outils principaux |
|---|---|---|
| 1 | Conteneurs | Docker, Docker Compose, reverse proxy Nginx, un VPS durci avec son propre domaine et HTTPS |
| 2 | CI/CD | GitHub Actions |
| 3 | Observabilité | Uptime Kuma, Prometheus, Grafana, Loki, Alloy, alertes |
| 4 | DevSecOps | Trivy, gestion des secrets, images signées |
| 5 | Cloud | AWS, Terraform |
| 6 | Orchestration | Kubernetes, GitOps |
| 7 | Journées de pannes | Pannes provoquées et rapports d'incident publics |

L'observabilité commence tôt : Uptime Kuma tourne dès la phase 1, et Prometheus, Grafana, Loki et Alloy rejoignent le VPS juste après FinancePilot, avant que la phase 3 n'ajoute tableaux de bord et alertes.

## Services

| Service | Rôle | Statut |
|---|---|---|
| Nginx | Reverse proxy : le point d'entrée unique, qui transmet les requêtes à chaque service | ✅ En marche en local et sur le VPS, public en HTTPS sur [victormetral.dev](https://victormetral.dev) (certificats Let's Encrypt renouvelés automatiquement) |
| Uptime Kuma | Surveillance de disponibilité et alertes — la surveillance passe avant les applications | ✅ En marche en local et sur le VPS (derrière Nginx, SQLite, joint par un tunnel SSH) ; alertes d'expiration des certificats par e-mail |
| FinancePilot | Mon application de finances personnelles (Angular, NestJS, PostgreSQL), construite avec une attention particulière à la sécurité et à l'IA, déployée automatiquement par GitHub Actions ([ADR-0004](docs/adr/0004-orchestra-hosts-financepilot.fr.md)) | 🔵 Page d'attente en ligne sur [financepilot.victormetral.dev](https://financepilot.victormetral.dev) ; application prévue en janvier 2027 |
| Observabilité | Prometheus (métriques), Loki et Alloy (journaux), Grafana (tableaux de bord), liés à `127.0.0.1` | ⏳ Prévu (janvier 2027) |
| Conservatoire polyglotte | Mon application multi-langages ([polyglotte](https://github.com/victormetral/polyglotte)) | ⏳ Prévu |

## Démarrage rapide

Prérequis : Docker avec Docker Compose.

```bash
git clone https://github.com/victormetral/orchestra.git
cd orchestra
docker compose up -d
```

Ouvrez ensuite <http://localhost:8080>. Seul Nginx est publié, et seulement sur `127.0.0.1` : Uptime Kuma est joignable à travers le reverse proxy, jamais directement.

## Décisions

Chaque choix technique important est consigné dans un **ADR** (*Architecture Decision Record*, fiche de décision d'architecture) — [liste complète](docs/adr/README.fr.md) :

- [ADR-0001 — Nom, périmètre et premier service](docs/adr/0001-name-scope-first-service.fr.md)
- [ADR-0002 — Reverse proxy : Nginx](docs/adr/0002-reverse-proxy-nginx.fr.md)
- [ADR-0003 — Hébergement : OVHcloud VPS-1](docs/adr/0003-hosting-ovhcloud-vps.fr.md)
- [ADR-0004 — Orchestra héberge FinancePilot, déployé par un utilisateur restreint](docs/adr/0004-orchestra-hosts-financepilot.fr.md)
- [ADR-0005 — Redémarrage automatique après les mises à jour qui l'exigent](docs/adr/0005-automatic-reboot.fr.md)
- [ADR-0006 — Virtualisation sur k12-lab : VirtualBox, avec la VBS coupée](docs/adr/0006-k12-lab-virtualization.fr.md)
- [ADR-0007 — HTTPS sur le VPS : le module ACME de Nginx, répété avec Pebble](docs/adr/0007-https-acme-pebble.fr.md)

Chaque commande tapée sur une machine est gardée dans un **runbook** (fiche d'exploitation), pour pouvoir reconstruire chacune sans aide : [VPS](docs/runbooks/vps.fr.md) · [Mac](docs/runbooks/mac.fr.md) · [debian-lab](docs/runbooks/debian-lab.fr.md) · [k12-lab](docs/runbooks/k12-lab.fr.md).

## Journal de bord

Voir [JOURNAL.fr.md](JOURNAL.fr.md) — une ligne par séance de travail.

## Règles de travail

- Petits pas : **une brique par séance**.
- Tout est **versionné et documenté** : une branche et une pull request par tâche, un commit et un push après chaque brique terminée, fusion sous un ou deux jours.
- **La sécurité d'abord** : aucun secret dans Git, aucune vérification TLS désactivée, moindre privilège.
- **Versions épinglées** : images Docker épinglées à une version (jamais `latest`), GitHub Actions épinglées par le SHA complet d'un commit.
- **Rien de privé sur Internet** : les services d'administration (Grafana, Prometheus, bases de données) n'écoutent que sur `127.0.0.1`.
- **Deux langues** : chaque fichier Markdown existe en anglais et en français (`.fr.md`).

---

Auteur : **Victor Metral** — Lyon · Licence : [MIT](LICENSE)
