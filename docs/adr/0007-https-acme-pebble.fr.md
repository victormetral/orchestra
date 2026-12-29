[English](0007-https-acme-pebble.md) · **Français**

# ADR-0007 — HTTPS sur le VPS : le module ACME de Nginx, répété avec Pebble

- **Date :** 2026-12-26
- **Statut :** Acceptée

## Contexte

L'[ADR-0002](0002-reverse-proxy-nginx.fr.md) a choisi Nginx parce qu'il gère désormais le HTTPS seul, avec son module ACME natif (*Automatic Certificate Management Environment*, environnement de gestion automatique des certificats). Elle laissait une vérification pour l'étape du VPS : l'image Docker contient-elle ce module ?

Vérification faite le 2026-12-26 : l'image officielle `nginx:1.30` (Nginx 1.30.9, Debian) livre `ngx_http_acme_module` 0.4.2 comme module dynamique. Une ligne `load_module` dans le `nginx.conf` principal l'active.

ufw autorise les ports 80 et 443 sur le VPS depuis le 2026-12-11, et `victormetral.dev` pointe vers lui ([docs/dns.fr.md](../dns.fr.md)). Trois questions restaient ouvertes :

1. Comment le Mac et le VPS partagent-ils une seule configuration ? Le Mac ne peut pas obtenir de vrai certificat, car le domaine pointe vers le VPS.
2. Où tester avant de demander un vrai certificat à Let's Encrypt ? Les essais ratés comptent dans ses limites d'utilisation.
3. Qu'est-ce qui devient public ? Uptime Kuma est un outil d'administration, et un outil d'administration n'est jamais public.

## Options

Où tester avant la production :

| Option | Où | Risque | Effort |
|---|---|---|---|
| A. Let's Encrypt production tout de suite | VPS | Des erreurs répétées peuvent atteindre les limites de la production | Le plus faible |
| B. Let's Encrypt pré-production (*staging*), puis production | VPS | Faible, mais rien ne peut être testé avant le VPS | Faible |
| **C. Pebble sur le Mac, puis B** ✅ | Mac, puis VPS | Le plus faible : les erreurs apparaissent en local, sans aucune requête à Let's Encrypt | Un fichier Compose de plus |

Comment le Mac et le VPS partagent la configuration :

| Option | Comment | Adaptée à Orchestra |
|---|---|---|
| **1. Un fichier de base et des fichiers de surcharge** ✅ | `compose.yaml` partout ; `compose.prod.yaml` ajouté sur le VPS ; `compose.pebble.yaml` ajouté pour la répétition | Les mêmes fichiers partout ; `docker compose config` montre le résultat fusionné |
| 2. Les profils Compose | Un seul fichier ; des services activés avec `--profile` | Les profils activent ou coupent des services entiers ; ici, le même service `nginx` a besoin de ports et de montages en plus |
| 3. Une copie des fichiers par machine | Dossiers ou branches séparés | Les copies divergent ; écartée |

Sources :

- Image officielle, Dockerfile stable avec `nginx-module-acme` : <https://github.com/nginx/docker-nginx/blob/master/stable/debian/Dockerfile>
- Référence du module (resolver, écoute sur le port 80, valeurs par défaut de `state_path` et `ssl_trusted_certificate`) : <https://github.com/nginx/nginx-acme>
- Environnement de pré-production de Let's Encrypt : <https://letsencrypt.org/fr/docs/staging-environment/>
- Pebble : <https://github.com/letsencrypt/pebble>
- Fusion des fichiers Compose (volumes fusionnés selon le chemin de montage, `COMPOSE_FILE`) : <https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/>
- Fin des e-mails d'expiration de Let's Encrypt : <https://letsencrypt.org/fr/docs/expiration-emails/>

## Décision

Option C, avec l'option 1.

- **Certificats :** Let's Encrypt, par le module ACME de Nginx et le défi HTTP-01 sur le port 80. Aucune adresse de contact : Let's Encrypt n'envoie plus d'e-mails d'expiration depuis le 2025-06-04, et le dépôt public reste sans adresse e-mail.
- **Uptime Kuma reste privé :** Nginx le sert sur le port 8080 du conteneur, publié seulement sur `127.0.0.1:8080`, sur le Mac comme sur le VPS. Le tunnel SSH vers le VPS ne change pas.
- **Site public :** les ports 80 et 443, seulement sur le VPS. Le port 80 répond aux défis ACME et redirige tout le reste vers le HTTPS. Le port 443 sert une page Orchestra minimale pour `victormetral.dev` et `www.victormetral.dev`, et une page d'attente pour `financepilot.victormetral.dev`, avec son propre certificat, jusqu'au déploiement de l'application.
- **L'émetteur** (le serveur ACME à qui demander) a son propre fichier, un par environnement dans `proxy/acme/`, toujours monté au même chemin (`/etc/nginx/conf.d/issuer.conf`). Les trois fichiers portent le même nom d'émetteur, `letsencrypt` : `public.conf` reste le même fichier partout.
- **L'état ACME** (clé du compte, certificats, clés privées) vit dans un volume Docker nommé sur le VPS. Il survit à un conteneur recréé : aucun certificat n'est demandé deux fois.
- **Ordre :** répétition avec Pebble sur le Mac → Let's Encrypt pré-production sur le VPS → Let's Encrypt production. La pré-production et la production ont chacune leur dossier d'état : un compte de pré-production n'est jamais réutilisé en production. Le nom d'émetteur reste le même, puisque `public.conf` y fait référence ; c'est le dossier d'état qui sépare les comptes.

```mermaid
flowchart TB
    subgraph mac["Mac : répétition"]
        direction TB
        M["compose.yaml<br/>+ compose.prod.yaml<br/>+ compose.pebble.yaml"] --> MN["nginx"]
        MN <-->|"ACME, HTTP-01 sur le port 80"| P["Pebble<br/>serveur ACME de test"]
    end
    subgraph vps["VPS : production"]
        direction TB
        V["compose.yaml<br/>+ compose.prod.yaml"] --> VN["nginx"]
        VN <-->|"1. d'abord"| S["Let's Encrypt<br/>pré-production"]
        VN <-->|"2. ensuite"| L["Let's Encrypt<br/>production"]
    end
    mac ~~~ vps
```

Répété le 2026-12-26, avant cette fiche, dans une copie jetable avec Pebble 2.10.3. Pebble a validé le défi HTTP-01 pour les deux noms et délivré un certificat. `https://victormetral.dev` a répondu avec la page Orchestra, vérifiée avec la racine de Pebble, sans désactiver la vérification TLS. Le port 80 a redirigé avec un `301`, et le dossier d'état contenait la clé du compte et le certificat.

Répété à nouveau le 2026-12-29 sur le Mac avec les fichiers définitifs : Pebble a délivré les certificats des trois noms, chacun a répondu en HTTPS, vérifié avec la racine de Pebble, et le port 80 a redirigé avec un `301`.

## Conséquences

- Positif : la configuration du VPS est testée sur le Mac avant d'arriver sur le VPS, sans une seule requête à Let's Encrypt.
- Positif : le Mac garde `http://localhost:8080`, et le tunnel vers le VPS garde `http://localhost:18080`.
- Négatif : trois fichiers Compose au lieu d'un. Sur le VPS, chaque commande demande les deux fichiers (`-f compose.yaml -f compose.prod.yaml`) ; en oublier un démarre Nginx sans son site public. Le runbook du VPS écrit la commande complète, et le réglage de `COMPOSE_FILE` sur le VPS se décide à cette étape.
- Négatif : le volume d'état ACME contient des clés privées. Il ne quitte jamais le VPS, sauf plus tard dans des sauvegardes chiffrées (Sprint 7).
- Sans les e-mails de Let's Encrypt, la sonde d'expiration des certificats d'Uptime Kuma (ce sprint) est la seule alarme avant qu'un certificat expire.
- Suite : les fichiers Nginx et Compose sur `feature/17-https`, la répétition avec Pebble sur le Mac, puis le VPS avec Let's Encrypt pré-production d'abord ; chaque commande entre dans le runbook du VPS.
