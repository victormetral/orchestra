[English](0003-hosting-ovhcloud-vps.md) · **Français**

# ADR-0003 — Hébergement : OVHcloud VPS-1

- **Date :** 2026-11-22
- **Statut :** Acceptée

## Contexte

Orchestra doit quitter mon Mac : un vrai domaine, HTTPS et SSH demandent un serveur joignable depuis Internet.
Il hébergera aussi FinancePilot, mon projet CDA : mon mentor a demandé un vrai serveur plutôt qu'une plateforme comme Railway.
Le budget est petit, les données doivent rester dans l'Union européenne, et AWS reste prévu pour la phase 5 (Terraform).

## Options

| Option | Prix | Lieu des données | Adéquation avec Orchestra |
|---|---|---|---|
| **OVHcloud VPS-1 (gamme 2027)** | à partir de 3,81 € HT/mois (12 mois), 4,49 € sans engagement | France (Gravelines) | Serveur Linux complet, prix fixe |
| **AWS Lightsail 4 Go** | 24 $/mois | Région au choix, entreprise américaine (CLOUD Act) | Même travail, environ 5 fois le prix |
| **Railway** | Selon l'usage | Entreprise américaine | Aucun serveur à gérer : rien à apprendre en exploitation |

Sources :

- Gamme VPS 2027 d'OVHcloud : <https://blog.ovhcloud.com/en/posts/vps-2027/>
- Offre Lightsail 4 Go : <https://www.vpsbenchmarks.com/hosters/amazon_lightsail/plans/4gb_2cores>
- Crédits de l'offre gratuite d'AWS (07/2025) : <https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan/>
- Tarifs de Railway : <https://railway.com/pricing>

## Décision

Nous louons un VPS-1 d'OVHcloud (gamme 2027) : 2 vCores, 4 Go de RAM, 40 Go NVMe, Debian 13, dans le datacenter de Gravelines, sans engagement.
C'est le serveur Linux complet le moins cher des trois, à prix fixe, avec des données stockées en France, et mon mentor l'a validé le 2026-11-07.
AWS Lightsail est écarté parce qu'il coûte environ cinq fois plus pour le même travail, et Railway parce qu'il cache le serveur que je dois apprendre à exploiter.

## Conséquences

- Positif : un vrai serveur Linux à exploiter, en France, pour environ 5,40 € par mois (TTC).
- Négatif : je suis responsable de sa sécurité (SSH, pare-feu, mises à jour, sauvegardes).
- Ensuite : ADR-0004 (Orchestra héberge FinancePilot, utilisateur de déploiement), puis nom de domaine et HTTPS.
- Plus tard : envisager l'engagement de 12 mois une fois l'usage réel mesuré.
