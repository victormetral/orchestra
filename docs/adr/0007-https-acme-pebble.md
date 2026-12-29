**English** · [Français](0007-https-acme-pebble.fr.md)

# ADR-0007 — HTTPS on the VPS: Nginx's ACME module, rehearsed with Pebble

- **Date:** 2026-12-26
- **Status:** Accepted

## Context

[ADR-0002](0002-reverse-proxy-nginx.md) chose Nginx because it now handles HTTPS on its own, with its native ACME module (Automatic Certificate Management Environment). It left one check for the VPS stage: does the Docker image include that module?

Check done on 2026-12-26: the official `nginx:1.30` image (Nginx 1.30.9, Debian) ships `ngx_http_acme_module` 0.4.2 as a dynamic module. One `load_module` line in the main `nginx.conf` turns it on.

ufw has allowed ports 80 and 443 on the VPS since 2026-12-11, and `victormetral.dev` points to it ([docs/dns.md](../dns.md)). Three questions were left open:

1. How do the Mac and the VPS share one configuration? The Mac cannot get a real certificate, because the domain points to the VPS.
2. Where do we test before asking Let's Encrypt for a real certificate? Failed attempts count against its rate limits.
3. What becomes public? Uptime Kuma is an admin tool, and admin tools are never public.

## Options

Where to test before production:

| Option | Where | Risk | Effort |
|---|---|---|---|
| A. Let's Encrypt production straight away | VPS | Repeated mistakes can hit the production rate limits | Lowest |
| B. Let's Encrypt staging, then production | VPS | Low, but nothing can be tested before the VPS | Low |
| **C. Pebble on the Mac, then B** ✅ | Mac, then VPS | Lowest: errors show up locally, with no request to Let's Encrypt | One more Compose file |

How the Mac and the VPS share the configuration:

| Option | How | Fit for Orchestra |
|---|---|---|
| **1. One base file plus override files** ✅ | `compose.yaml` everywhere; `compose.prod.yaml` added on the VPS; `compose.pebble.yaml` added for the rehearsal | Same files everywhere; `docker compose config` shows the merged result |
| 2. Compose profiles | One file; services switched on with `--profile` | Profiles switch whole services on or off; here the same `nginx` service needs extra ports and mounts |
| 3. One copy of the files per machine | Separate folders or branches | The copies drift apart; rejected |

Sources:

- Official image, stable Dockerfile with `nginx-module-acme`: <https://github.com/nginx/docker-nginx/blob/master/stable/debian/Dockerfile>
- Module reference (resolver, port 80 listener, `state_path`, `ssl_trusted_certificate` defaults): <https://github.com/nginx/nginx-acme>
- Let's Encrypt staging environment and Pebble: <https://letsencrypt.org/docs/staging-environment/>
- Pebble: <https://github.com/letsencrypt/pebble>
- Merging Compose files (volumes merged by mount path, `COMPOSE_FILE`): <https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/>
- End of Let's Encrypt expiration emails: <https://letsencrypt.org/2025/06/26/expiration-notification-service-has-ended/>

## Decision

Option C, with option 1.

- **Certificates:** Let's Encrypt, through Nginx's ACME module and the HTTP-01 challenge on port 80. No contact address: Let's Encrypt stopped sending expiration emails on 2025-06-04, and the public repository stays free of email addresses.
- **Uptime Kuma stays private:** Nginx serves it on container port 8080, published on `127.0.0.1:8080` only, on the Mac and on the VPS. The SSH tunnel to the VPS stays the same.
- **Public site:** ports 80 and 443 only on the VPS. Port 80 answers the ACME challenges and redirects everything else to HTTPS. Port 443 serves a minimal Orchestra page for `victormetral.dev` and `www.victormetral.dev`, and a waiting page for `financepilot.victormetral.dev`, with its own certificate, until the application is deployed.
- **The issuer** (which ACME server to ask) lives in its own file, one per environment in `proxy/acme/`, always mounted at the same path (`/etc/nginx/conf.d/issuer.conf`). All three files use the same issuer name, `letsencrypt`, so `public.conf` stays the same file everywhere.
- **The ACME state** (account key, certificates, private keys) lives in a named Docker volume on the VPS. It survives a recreated container, so no certificate is requested twice.
- **Order:** Pebble rehearsal on the Mac → Let's Encrypt staging on the VPS → Let's Encrypt production. Staging and production each get their own state directory, so a staging account is never reused in production. The issuer name stays the same, because `public.conf` refers to it; the state directory is what keeps the accounts apart.

```mermaid
flowchart TB
    subgraph mac["Mac: rehearsal"]
        direction TB
        M["compose.yaml<br/>+ compose.prod.yaml<br/>+ compose.pebble.yaml"] --> MN["nginx"]
        MN <-->|"ACME, HTTP-01 on port 80"| P["Pebble<br/>test ACME server"]
    end
    subgraph vps["VPS: production"]
        direction TB
        V["compose.yaml<br/>+ compose.prod.yaml"] --> VN["nginx"]
        VN <-->|"1. first"| S["Let's Encrypt<br/>staging"]
        VN <-->|"2. then"| L["Let's Encrypt<br/>production"]
    end
    mac ~~~ vps
```

Rehearsed on 2026-12-26, before this record, in a throwaway copy with Pebble 2.10.3. Pebble validated HTTP-01 for both names and issued a certificate. `https://victormetral.dev` answered with the Orchestra page, checked against Pebble's root, without turning TLS verification off. Port 80 redirected with a `301`, and the state directory held the account key and the certificate.

Rehearsed again on 2026-12-29 on the Mac with the final files: Pebble issued certificates for the three names, each one answered over HTTPS, checked against Pebble's root, and port 80 redirected with a `301`.

## Consequences

- Positive: the VPS configuration is tested on the Mac before it reaches the VPS, without a single request to Let's Encrypt.
- Positive: the Mac keeps `http://localhost:8080`, and the VPS tunnel keeps `http://localhost:18080`.
- Negative: three Compose files instead of one. On the VPS every command needs both files (`-f compose.yaml -f compose.prod.yaml`); forgetting one starts Nginx without its public site. The VPS runbook writes the full command, and setting `COMPOSE_FILE` on the VPS is decided at that step.
- Negative: the ACME state volume holds private keys. It never leaves the VPS, except later in encrypted backups (Sprint 7).
- Without Let's Encrypt's emails, the Uptime Kuma certificate expiry probe (this sprint) is the only alarm before a certificate expires.
- Next: the Nginx and Compose files on `feature/17-https`, the Pebble rehearsal on the Mac, then the VPS with Let's Encrypt staging first; each command goes into the VPS runbook.
