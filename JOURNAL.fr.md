[English](JOURNAL.md) · **Français**

# Journal

Une ligne par séance de travail.

- 2026-10-20 — Lancement du projet : ADR-0001 (nom `orchestra`, Uptime Kuma d'abord, local → VPS → AWS), dépôt créé.
- 2026-10-20 — Uptime Kuma en marche en local (Docker Compose, SQLite, volume persistant, lié à 127.0.0.1).
- 2026-10-21 — Plan directeur validé ; reverse proxy Caddy devant Uptime Kuma (localhost:8080), port direct retiré.
- 2026-10-25 — Reverse proxy passé de Caddy à Nginx 1.30 (ADR-0002) ; en-têtes WebSocket ajoutés et vérifiés (101 dans les journaux).
- 2026-11-02 — Bases du dépôt (.gitignore, .editorconfig, licence MIT), README mis à jour, Dependabot, main protégée, première sonde Uptime Kuma (Nginx, 200 OK).
- 2026-11-18 — VPS-1 d'OVHcloud commandé (Debian 13, Gravelines, sans engagement).
- 2026-11-19 — VPS sécurisé : SSH par clés uniquement, connexion root interdite, ufw (port 22 seulement, IPv4 et IPv6), mises à jour de sécurité automatiques, nouveau noyau chargé.
- 2026-11-21 — Docker Engine 29.10 et Compose v5.8 installés sur le VPS depuis le dépôt apt officiel de Docker ; test hello-world réussi.
- 2026-11-22 — ADR-0003 (hébergement : OVHcloud VPS-1) et un modèle de pull request.
- 2026-11-23 — ADR-0004 : Orchestra héberge FinancePilot, déployé par un utilisateur restreint (clé SSH limitée à un seul script), avec un schéma de déploiement Mermaid.
