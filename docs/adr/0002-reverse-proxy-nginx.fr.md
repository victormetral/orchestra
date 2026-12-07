[English](0002-reverse-proxy-nginx.md) · **Français**

# ADR-0002 — Reverse proxy : Nginx

- **Date :** 2026-10-25
- **Statut :** Acceptée

## Contexte

Orchestra hébergera plusieurs services, mais un seul point d'entrée doit être exposé.
Un reverse proxy reçoit chaque requête et la transmet au bon service sur le réseau Docker privé.
Il doit aussi gérer HTTPS automatiquement quand Orchestra passera sur un VPS.

## Options

| Option | HTTPS | Configuration | Adéquation avec Orchestra |
|---|---|---|---|
| **Caddy** | Automatique (Let's Encrypt intégré) | `Caddyfile` court | Simple, mais rare en entreprise |
| **Traefik** | Automatique (ACME intégré) | Étiquettes Docker sur chaque service | Puissant, mais plus de notions à apprendre |
| **Nginx** | Automatique (module ACME natif depuis 2025) | `nginx.conf` plus long | Le plus utilisé, standard de l'industrie |

Sources :

- HTTPS automatique de Caddy : <https://caddyserver.com/docs/automatic-https>
- ACME dans Traefik : <https://doc.traefik.io/traefik/https/acme/>
- ACME natif dans Nginx : <https://blog.nginx.org/?p=74612>
- Parts de marché des serveurs web : <https://w3techs.com/technologies/overview/web_server>

## Décision

Nous utilisons Nginx, épinglé à `nginx:1.30` (la branche stable).
C'est le serveur web le plus utilisé aujourd'hui, et il gère désormais HTTPS automatiquement avec son module ACME natif.
Caddy est écarté parce qu'il est rare en entreprise.
Traefik sera reconsidéré à l'étape Kubernetes.

## Conséquences

- Positif : Nginx est une compétence plus recherchée sur le marché du travail.
- Négatif : une configuration plus longue et plus de risques d'erreur qu'avec Caddy.
- Ensuite : le service `caddy` est remplacé par `nginx` dans `compose.yaml`, avec `proxy/nginx.conf` ; `localhost:8080` ne change pas.
- Plus tard : à l'étape VPS, vérifier que l'image Docker contient le module ACME.
