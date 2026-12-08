**English** · [Français](dns.fr.md)

# DNS — victormetral.dev

The domain `victormetral.dev` is registered at OVHcloud, which also hosts its DNS zone.
This page lists the records that point to the VPS and how to check them.

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Resolver (ISP cache)
    participant O as OVHcloud DNS (dns17 / ns17)
    participant V as VPS (Debian 13)
    B->>R: www.victormetral.dev?
    R->>O: www.victormetral.dev?
    O-->>R: CNAME victormetral.dev.<br/>A 159.173.142.72<br/>AAAA 2001:41d0:305:2100::1:9c19
    R-->>B: same answer, cached for 3600 s
    B->>V: HTTPS request (Nginx, next step)
```

## Records

Which name leads where:

```mermaid
flowchart LR
    www["www.victormetral.dev"] -- CNAME --> apex["victormetral.dev"]
    apex -- "A + AAAA" --> vps["VPS<br/>159.173.142.72<br/>2001:41d0:305:2100::1:9c19"]
    fp["financepilot.victormetral.dev"] -- "A + AAAA" --> vps
    brevo["Brevo TXT records<br/>(later)"] -.-> fp
```

| Name | Type | Target | Role |
|---|---|---|---|
| `@` (victormetral.dev) | A | `159.173.142.72` | IPv4 address of the VPS |
| `@` | AAAA | `2001:41d0:305:2100::1:9c19` | IPv6 address of the VPS |
| `www` | CNAME | `victormetral.dev.` | Alias: follows the domain, so there is only one address to maintain |
| `financepilot` | A | `159.173.142.72` | FinancePilot ([ADR-0004](adr/0004-orchestra-hosts-financepilot.md)), IPv4 address of the VPS |
| `financepilot` | AAAA | `2001:41d0:305:2100::1:9c19` | FinancePilot, IPv6 address of the VPS (A + AAAA, not a CNAME: see the rules) |
| `@` | NS | `dns17.ovh.net.`, `ns17.ovh.net.` | Authoritative name servers (OVHcloud) |
| `@` | MX, SPF, TXT | OVHcloud mail servers | E-mail records, kept as provided by OVHcloud |
| `ftp` | CNAME | `victormetral.dev.` | Default OVHcloud record, unused |

- Default TTL: **3600 seconds** (1 hour): a resolver keeps an answer that long.
- Negative answers ("this record does not exist") are cached for **60 seconds**: the last value of the SOA record.

## Check the records

```bash
dig +short victormetral.dev A @dns17.ovh.net
dig +short victormetral.dev AAAA @dns17.ovh.net
dig +short www.victormetral.dev @dns17.ovh.net
dig +short financepilot.victormetral.dev A @dns17.ovh.net
dig +short financepilot.victormetral.dev AAAA @dns17.ovh.net
dig +short financepilot.victormetral.dev @1.1.1.1
```

Asking `dns17.ovh.net` directly bypasses every cache: the answer is the current zone.
A public resolver such as Cloudflare's `1.1.1.1` shows what the rest of the Internet sees, cache included.
Without `@dns17.ovh.net`, the resolver may still return a cached answer until its TTL expires; `dig +noall +answer victormetral.dev A` shows the seconds left.

## Rules

- A CNAME cannot share its name with any other record ([RFC 1034, §3.6.2](https://www.rfc-editor.org/rfc/rfc1034)): delete the old records before creating an alias.
- A name that will also carry other records (for example the TXT records an e-mail service such as Brevo asks for) gets A + AAAA, never a CNAME: OVHcloud warns that a CNAME next to a TXT record on the same name works only partially or not at all ([OVHcloud guide, in French](https://docs.ovhcloud.com/fr/guides/web-cloud/domains/dns-zone-records.md)). That is why `financepilot` is not an alias like `www`.
- If the VPS address ever changes, update four records: `@` A, `@` AAAA, `financepilot` A and `financepilot` AAAA (`www` follows on its own).
- Change an existing record instead of adding a second one: two `A` records would send part of the visitors to the old address.
- Use the IPv6 address that starts with `2001:41d0`, never the `fe80::` link-local address shown by `ip -brief address`.
- OVHcloud keeps the history of the zone: any previous version can be compared or restored from the console.
- `.dev` is on the HSTS preload list: browsers open the site over HTTPS only (next step: Nginx with an automatic certificate).

## History

- 2026-12-05 — `@ A` changed from `213.186.33.5` (OVHcloud default page) to the VPS.
- 2026-12-07 — `@ AAAA` added; `www` turned into a CNAME (its old `A` and `TXT "3|welcome"` records removed).
- 2026-12-08 — `financepilot` A and AAAA added for FinancePilot (13 records in the zone).
