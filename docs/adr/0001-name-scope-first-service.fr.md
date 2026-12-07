[English](0001-name-scope-first-service.md) · **Français**

# ADR-0001 — Nom, périmètre et premier service

- **Date :** 2026-10-20
- **Statut :** Acceptée

## Contexte

Je lance une plateforme de production personnelle pour héberger, surveiller et sécuriser mes propres applications.
Elle doit grandir avec mon parcours (conteneurs, CI/CD, observabilité, DevSecOps, Terraform, Kubernetes) et rester gérable avec environ 30 minutes de travail par jour.

Trois choses doivent être décidées avant d'écrire la moindre ligne de code : **quoi héberger en premier**, **où le faire tourner** et **comment l'appeler**.

## Décision 1 — Premier service : Uptime Kuma

| Option | Avantages | Inconvénients |
|---|---|---|
| **Uptime Kuma** ✅ | Aucun code applicatif à écrire : du travail d'exploitation pur. Surveillera chaque service à venir. | Ce n'est pas ma propre application |
| Conservatoire polyglotte | Ma propre application multi-langages | Première étape plus lourde |
| FinancePilot | Mon projet principal | Encore en construction |
| Todo App | Déjà conteneurisée | Projet d'équipe : je ne peux pas défendre seul chaque ligne |

**Choix :** Uptime Kuma d'abord, puis le Conservatoire polyglotte.
En production, la surveillance arrive **avant** les applications qu'elle surveille.

## Décision 2 — Périmètre : local, puis VPS, puis AWS

| Option | Avantages | Inconvénients |
|---|---|---|
| **Local (macOS, Docker Desktop)** ✅ d'abord | Gratuit, sans risque, retour rapide | Inaccessible depuis Internet |
| VPS (serveur Linux loué) | Vrai domaine, HTTPS, SSH : de la vraie exploitation | Petit coût mensuel, doit être durci |
| AWS | Ce qu'utilisent la plupart des entreprises | Complexe, risque de factures imprévues |

**Choix :** commencer en local, migrer vers un VPS à la fin de la phase 1, passer sur AWS (avec Terraform et des alertes de budget) en phase 5.

**Périmètre de la version 1 :** Docker Compose + un reverse proxy + Uptime Kuma + ce dépôt public (README, ADR, journal).

## Décision 3 — Nom : `orchestra`

| Option | Commentaire |
|---|---|
| **`orchestra`** ✅ | Orchestrer des services — et un clin d'œil à mon parcours de pianiste concertiste |
| `tempo-cloud` | Joli, moins explicite |
| `metral-cloud` | Clair, mais neutre |
| `homelab` | Très courant, peu distinctif |

## Conséquences

- **GitHub (public)** est la vitrine : code, README, ADR et historique montrent la progression.
- **Notion (privé)** est mon carnet de bord : tâches, séances, décisions en cours.
- Aucun coût au départ. L'étape VPS demandera DNS, HTTPS (Let's Encrypt), SSH et durcissement du serveur.
- Chaque nouveau choix important a son propre ADR dans `docs/adr/`.
