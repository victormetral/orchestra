[English](0004-orchestra-hosts-financepilot.md) · **Français**

# ADR-0004 — Orchestra héberge FinancePilot, déployé par un utilisateur restreint

- **Date :** 2026-11-22
- **Statut :** Acceptée

## Contexte

FinancePilot, mon projet CDA, a besoin d'un vrai serveur de production : mon mentor l'a demandé à la place de Railway (ADR-0003).
Orchestra tourne déjà sur ce serveur et gère le reverse proxy, le domaine et la surveillance.
GitHub Actions doit déployer FinancePilot automatiquement après chaque fusion sur `main`, sans jamais se connecter en root.

## Décision 1 — Qui gère quoi

- Orchestra gère la configuration du serveur : Nginx et le fichier Compose de production de chaque service.
- FinancePilot publie seulement ses images sur GHCR : `ghcr.io/victormetral/financepilot-api` et `ghcr.io/victormetral/financepilot-web`, étiquetées avec le SHA du commit.
- Un seul domaine pour l'application : `/` mène au front (port 8080), `/api` à l'API (port 3000). Les ports internes ne sont jamais publiés sur l'hôte.

## Décision 2 — Comment l'utilisateur de déploiement atteint Docker

| Option | Sécurité | Effort |
|---|---|---|
| `deploy` dans le groupe `docker` | Équivaut à root : une clé volée, c'est un serveur perdu | Très simple |
| Docker sans root (*rootless*) | Bonne | Un second démon Docker ; les ports sous 1024 demandent un réglage de plus |
| **Clé SSH limitée à un seul script de déploiement** ✅ | La clé ne peut lancer que le déploiement | Un petit script à écrire |

**Choix :** un utilisateur `deploy` dédié, sans mot de passe, autorisé à lancer avec `sudo` un seul script appartenant à root.
Sa clé SSH, utilisée seulement par GitHub Actions, est limitée par `command=` et `restrict` dans `authorized_keys` : quoi que demande la connexion, SSH lance ce script.
Le script vérifie le SHA de commit demandé, l'écrit dans le `.env` du serveur, puis lance `docker compose pull` et `docker compose up -d`.
Pour revenir en arrière, on redéploie le SHA précédent.

### Déroulé du déploiement

```mermaid
sequenceDiagram
  autonumber
  participant Dev as Développeur
  participant CI as CI de FinancePilot (GitHub Actions)
  participant GHCR as GHCR
  participant VPS as VPS d'Orchestra
  Dev->>CI: fusionne une pull request sur main
  CI->>CI: construit les images + analyse Trivy
  CI->>GHCR: pousse les images étiquetées avec le SHA du commit
  CI->>VPS: SSH en tant que deploy (clé restreinte)
  Note over VPS: command= impose le script de déploiement
  VPS->>VPS: écrit le SHA dans .env
  VPS->>GHCR: docker compose pull
  VPS->>VPS: docker compose up -d
```

Sources :

- Le groupe docker donne des droits équivalents à root : <https://docs.docker.com/engine/install/linux-postinstall/>
- Le mode rootless et ses limites : <https://docs.docker.com/engine/security/rootless/>
- `command=` et `restrict` dans `authorized_keys` : <https://man.openbsd.org/sshd#AUTHORIZED_KEYS_FILE_FORMAT>

## Conséquences

- Positif : une clé de déploiement volée ne peut que redéployer FinancePilot, pas prendre le contrôle du serveur.
- Négatif : un script de plus à écrire, tester et garder dans le dépôt.
- Ensuite : créer l'utilisateur `deploy` sur le VPS, puis le script de déploiement et le fichier Compose de production.
- Plus tard : les images GHCR sont privées par défaut ; les rendre publiques (ou ajouter un jeton en lecture seule) avant le premier pull.
