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
- 2026-12-04 — Snapshot OVHcloud du serveur durci (`socle-durci-2026-12-04`), pris depuis la console ; aucun redémarrage.
- 2026-12-05 — Noyau 6.12.118 activé par un redémarrage contrôlé (en attente depuis le 2026-11-23) ; l'enregistrement A de `victormetral.dev` pointe vers le VPS.
- 2026-12-07 — DNS terminé (AAAA, `www` en CNAME) et documenté ; README mis à jour ; chaque fichier Markdown en anglais et en français.
- 2026-12-08 — Redémarrage automatique à 04:00 UTC quand une mise à jour l'exige (ADR-0005), vérifié avec `apt-config dump` ; premier runbook du VPS ; `financepilot.victormetral.dev` pointe vers le VPS (A + AAAA).
- 2026-12-09 — Orchestra tourne sur le VPS depuis `/srv/orchestra` (Nginx sur `127.0.0.1:8080` seulement, atteint par un tunnel SSH) ; Uptime Kuma 2 configuré avec SQLite ; section 6 du runbook. Runbook du VPS remis dans l'ordre des dates (le déploiement devient la section 10), avec toutes les sections, du premier accès à l'utilisateur `deploy`, désormais écrites d'après l'historique des commandes du serveur ; runbook du Mac (outils, commits signés, gitleaks, raccourcis SSH, pile locale) ; runbook de debian-lab, comparé au VPS.
- 2026-12-13 — Labo Windows : mini PC k12-lab mis en service (BIOS, compte local, Tailscale en mode sans surveillance, Bureau à distance par Tailscale seulement, pas de veille, BitLocker actif avec TPM et clé de récupération) et son runbook.
- 2026-12-20 — Virtualisation de k12-lab (ADR-0006) : VirtualBox 7.2.24 avec son Extension Pack et le réseau NAT `NatNetwork10` (installés le 2026-12-15), VBS et intégrité de la mémoire coupées en suivant le guide d'OpenClassrooms (2026-12-16), vérifiées en lecture seule aujourd'hui ; section 8 du runbook, avec le retour en arrière. Matériel de k12-lab relevé en PowerShell (runbook, "La machine").
- 2026-12-26 — k12-lab installé à Lyon : routeur 4G (TP-Link Archer MR600, Multi-SIM Internet d'Orange) en Ethernet, joint par Tailscale seulement ; SIM activée dans l'app Orange, profil de données mobiles `orange.fr` ; redémarrage après une coupure de courant testé ; section 7 du runbook et mode clavier Unicode de Windows App.
- 2026-12-29 — HTTPS en service sur le VPS (ADR-0007) : chaque fichier du proxy et de Compose reçoit un bandeau et des commentaires en fin de ligne ; répétition avec Pebble réussie sur le Mac pour les trois noms (PR #23) ; ports 80/443 servis par Nginx, pré-production puis production de Let's Encrypt (PR #24), avec `COMPOSE_FILE` fixé dans un `.env` sur le VPS. Alertes d'expiration des certificats : sondes Uptime Kuma pour les deux sites, envoyées par e-mail via Brevo depuis `alerts.victormetral.dev` (DKIM et DMARC validés, clé SMTP limitée aux adresses du VPS) ; sections 11 et 12 du runbook du VPS, page DNS mise à jour.
- 2026-12-30 — README mis à jour pour le nouveau parcours (cybersécurité, puis ingénierie de l'IA, avec OpenClassrooms) ; FinancePilot décrit comme une application de finances personnelles orientée sécurité et IA.
