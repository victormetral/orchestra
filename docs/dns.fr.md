[English](dns.md) · **Français**

# DNS — victormetral.dev

Le domaine `victormetral.dev` est enregistré chez OVHcloud, qui héberge aussi sa zone DNS.
Cette page liste les enregistrements qui pointent vers le VPS et la façon de les vérifier.

```mermaid
sequenceDiagram
    participant B as Navigateur
    participant R as Résolveur (cache du FAI)
    participant O as DNS d'OVHcloud (dns17 / ns17)
    participant V as VPS (Debian 13)
    B->>R: www.victormetral.dev ?
    R->>O: www.victormetral.dev ?
    O-->>R: CNAME victormetral.dev.<br/>A 159.173.142.72<br/>AAAA 2001:41d0:305:2100::1:9c19
    R-->>B: même réponse, gardée en cache 3600 s
    B->>V: requête HTTPS (Nginx, prochaine étape)
```

## Enregistrements

Quel nom mène où :

```mermaid
flowchart LR
    www["www.victormetral.dev"] -- CNAME --> apex["victormetral.dev"]
    apex -- "A + AAAA" --> vps["VPS<br/>159.173.142.72<br/>2001:41d0:305:2100::1:9c19"]
    fp["financepilot.victormetral.dev"] -- "A + AAAA" --> vps
    brevo["Enregistrements TXT de Brevo<br/>(plus tard)"] -.-> fp
    alerts["alerts.victormetral.dev<br/>(sans adresse)"] -- "TXT + 2 CNAME DKIM + DMARC" --> bv["Brevo<br/>alertes par e-mail"]
```

| Nom | Type | Cible | Rôle |
|---|---|---|---|
| `@` (victormetral.dev) | A | `159.173.142.72` | Adresse IPv4 du VPS |
| `@` | AAAA | `2001:41d0:305:2100::1:9c19` | Adresse IPv6 du VPS |
| `www` | CNAME | `victormetral.dev.` | Alias : suit le domaine, il n'y a donc qu'une adresse à maintenir |
| `financepilot` | A | `159.173.142.72` | FinancePilot ([ADR-0004](adr/0004-orchestra-hosts-financepilot.fr.md)), adresse IPv4 du VPS |
| `financepilot` | AAAA | `2001:41d0:305:2100::1:9c19` | FinancePilot, adresse IPv6 du VPS (A + AAAA, pas de CNAME : voir les règles) |
| `@` | NS | `dns17.ovh.net.`, `ns17.ovh.net.` | Serveurs de noms qui font autorité (OVHcloud) |
| `@` | MX, SPF, TXT | Serveurs de courrier d'OVHcloud | Enregistrements e-mail, gardés tels qu'OVHcloud les a créés |
| `ftp` | CNAME | `victormetral.dev.` | Enregistrement par défaut d'OVHcloud, inutilisé |
| `alerts` | TXT | `brevo-code:6145457617f4a1df8f6b8d391498ffd6` | Prouve à Brevo que le domaine est à moi (valeur publique, pas un secret) |
| `brevo1._domainkey.alerts` | CNAME | `b1.alerts-victormetral-dev.dkim.brevo.com.` | Première clé DKIM, publiée par Brevo |
| `brevo2._domainkey.alerts` | CNAME | `b2.alerts-victormetral-dev.dkim.brevo.com.` | Seconde clé DKIM, publiée par Brevo |
| `_dmarc.alerts` | TXT | `v=DMARC1; p=none; rua=mailto:rua@dmarc.brevo.com` | Politique DMARC : observation seule (`p=none`), rapports groupés envoyés à Brevo |

- TTL par défaut : **3600 secondes** (1 heure) : un résolveur garde une réponse pendant cette durée.
- Les réponses négatives ("cet enregistrement n'existe pas") restent en cache **60 secondes** : la dernière valeur de l'enregistrement SOA.

## Vérifier les enregistrements

```bash
dig +short victormetral.dev A @dns17.ovh.net
dig +short victormetral.dev AAAA @dns17.ovh.net
dig +short www.victormetral.dev @dns17.ovh.net
dig +short financepilot.victormetral.dev A @dns17.ovh.net
dig +short financepilot.victormetral.dev AAAA @dns17.ovh.net
dig +short financepilot.victormetral.dev @1.1.1.1
dig +short TXT alerts.victormetral.dev @dns17.ovh.net
dig +short CNAME brevo1._domainkey.alerts.victormetral.dev @dns17.ovh.net
dig +short CNAME brevo2._domainkey.alerts.victormetral.dev @dns17.ovh.net
dig +short TXT _dmarc.alerts.victormetral.dev @dns17.ovh.net
```

Interroger directement `dns17.ovh.net` contourne tous les caches : la réponse est la zone actuelle.
Un résolveur public comme `1.1.1.1` (Cloudflare) montre ce que voit le reste d'Internet, cache compris.
Sans `@dns17.ovh.net`, le résolveur peut encore renvoyer une réponse en cache jusqu'à la fin de son TTL ; `dig +noall +answer victormetral.dev A` affiche les secondes restantes.

## Règles

- Un CNAME ne peut partager son nom avec aucun autre enregistrement ([RFC 1034, §3.6.2](https://www.rfc-editor.org/rfc/rfc1034)) : supprimer les anciens enregistrements avant de créer un alias.
- Un nom qui portera aussi d'autres enregistrements (par exemple les TXT qu'un service d'e-mail comme Brevo demande) reçoit A + AAAA, jamais un CNAME : OVHcloud prévient qu'un CNAME à côté d'un TXT sur le même nom ne fonctionne "que partiellement ou pas du tout" ([guide OVHcloud](https://docs.ovhcloud.com/fr/guides/web-cloud/domains/dns-zone-records.md)). C'est pourquoi `financepilot` n'est pas un alias comme `www`.
- Si l'adresse du VPS change un jour, mettre à jour quatre enregistrements : `@` A, `@` AAAA, `financepilot` A et `financepilot` AAAA (`www` suit tout seul).
- Un CNAME qui pointe hors de la zone se termine par un point (`…dkim.brevo.com.`) : sans lui, OVHcloud lit la cible comme relative et y ajoute `victormetral.dev` ([guide OVHcloud](https://docs.ovhcloud.com/fr/guides/web-cloud/email-and-collaborative-solutions/microsoft-exchange/exchange-dns-cname)).
- Les enregistrements `alerts` servent seulement à envoyer des e-mails : `alerts.victormetral.dev` n'a pas d'adresse et ne reçoit aucun courrier. Leur rôle est expliqué dans le [runbook du VPS, section 12](runbooks/vps.fr.md#12-alertes-dexpiration-des-certificats-par-e-mail).
- Modifier un enregistrement existant plutôt qu'en ajouter un second : deux enregistrements `A` enverraient une partie des visiteurs vers l'ancienne adresse.
- Utiliser l'adresse IPv6 qui commence par `2001:41d0`, jamais l'adresse *link-local* `fe80::` affichée par `ip -brief address`.
- OVHcloud garde l'historique de la zone : chaque version précédente peut être comparée ou restaurée depuis la console.
- `.dev` est dans la liste HSTS preload : les navigateurs n'ouvrent le site qu'en HTTPS (Nginx avec des certificats automatiques depuis le 2026-12-29 : [runbook du VPS, section 11](runbooks/vps.fr.md#11-https--ports-80443-et-site-public)).

## Historique

- 2026-12-05 — `@ A` passe de `213.186.33.5` (page par défaut d'OVHcloud) au VPS.
- 2026-12-07 — `@ AAAA` ajouté ; `www` devient un CNAME (ses anciens enregistrements `A` et `TXT "3|welcome"` supprimés).
- 2026-12-08 — `financepilot` A et AAAA ajoutés pour FinancePilot (13 enregistrements dans la zone).
- 2026-12-29 — Quatre enregistrements ajoutés pour les alertes par e-mail envoyées par Brevo depuis `alerts.victormetral.dev` (TXT, deux CNAME DKIM, DMARC), vérifiés avec `dig` et par Brevo.
