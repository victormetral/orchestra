**English** · [Français](README.fr.md)

# 🎼 Orchestra

**My personal production platform** — a small cloud I build, run and secure myself, step by step, to host and monitor my own applications.

> From concert pianist to platform engineer: after years of performing with an orchestra, I'm now learning to *orchestrate* services.

![Status](https://img.shields.io/badge/status-phase%201%20in%20progress-blue)

## Why this project

My other projects show that I can **build** applications.
Orchestra shows that I can **run them in production**: deploy them automatically, monitor them, secure them, and recover when something breaks.

It grows with my learning path toward cybersecurity and AI engineering (OpenClassrooms: IT technician, then systems, networks and cybersecurity administrator, then a Master's degree in information-systems security), one small, documented step at a time.

## Environments

| Stage | Where | Goal | Status |
|---|---|---|---|
| 1 | **Local** (macOS, Docker Desktop) | Build and test the stack safely, at no cost | 🔵 In progress |
| — | **Linux lab** (Debian 13 VM in UTM, reached over SSH) | Rehearse server administration before the VPS | ✅ Ready |
| — | **Windows lab** (mini PC k12-lab, Windows 11 Pro, reached over Tailscale) | Windows Server, Active Directory and networking labs on x86-64 | 🔵 In progress |
| 2 | **VPS** (OVHcloud VPS-1, Debian 13) | Real domain ([DNS](docs/dns.md)), HTTPS, SSH, server hardening | 🔵 In progress |
| 3 | **AWS** | Infrastructure as Code with Terraform, budget alerts | ⏳ Planned |

## Roadmap

| Phase | Topic | Main tools |
|---|---|---|
| 1 | Containers | Docker, Docker Compose, Nginx reverse proxy, a hardened VPS with its own domain and HTTPS |
| 2 | CI/CD | GitHub Actions |
| 3 | Observability | Uptime Kuma, Prometheus, Grafana, Loki, Alloy, alerts |
| 4 | DevSecOps | Trivy, secrets management, signed images |
| 5 | Cloud | AWS, Terraform |
| 6 | Orchestration | Kubernetes, GitOps |
| 7 | Chaos days | Planned failures and public incident reports |

Observability starts early: Uptime Kuma runs from phase 1, and Prometheus, Grafana, Loki and Alloy join the VPS right after FinancePilot, before phase 3 adds dashboards and alerts.

## Services

| Service | Role | Status |
|---|---|---|
| Nginx | Reverse proxy: the single entry point, forwards requests to each service | ✅ Running locally and on the VPS, public over HTTPS at [victormetral.dev](https://victormetral.dev) (Let's Encrypt certificates renewed automatically) |
| Uptime Kuma | Availability monitoring and alerts — monitoring comes before applications | ✅ Running locally and on the VPS (behind Nginx, SQLite, reached through an SSH tunnel); certificate-expiry alerts by e-mail |
| FinancePilot | My personal finance app (Angular, NestJS, PostgreSQL), built with a security and AI focus, deployed automatically by GitHub Actions ([ADR-0004](docs/adr/0004-orchestra-hosts-financepilot.md)) | 🔵 Waiting page live at [financepilot.victormetral.dev](https://financepilot.victormetral.dev); application planned for January 2027 |
| Observability | Prometheus (metrics), Loki and Alloy (logs), Grafana (dashboards), bound to `127.0.0.1` | ⏳ Planned (January 2027) |
| Conservatoire polyglotte | My multi-language application ([polyglotte](https://github.com/victormetral/polyglotte)) | ⏳ Planned |

## Quick start

Requirements: Docker with Docker Compose.

```bash
git clone https://github.com/victormetral/orchestra.git
cd orchestra
docker compose up -d
```

Then open <http://localhost:8080>. Only Nginx is published, and only on `127.0.0.1`: Uptime Kuma is reachable through the reverse proxy, never directly.

## Decisions

Every important technical choice is recorded as an **Architecture Decision Record (ADR)** — [full list](docs/adr/README.md):

- [ADR-0001 — Name, scope and first service](docs/adr/0001-name-scope-first-service.md)
- [ADR-0002 — Reverse proxy: Nginx](docs/adr/0002-reverse-proxy-nginx.md)
- [ADR-0003 — Hosting: OVHcloud VPS-1](docs/adr/0003-hosting-ovhcloud-vps.md)
- [ADR-0004 — Orchestra hosts FinancePilot, deployed by a restricted user](docs/adr/0004-orchestra-hosts-financepilot.md)
- [ADR-0005 — Automatic reboot after updates that need it](docs/adr/0005-automatic-reboot.md)
- [ADR-0006 — Virtualisation on k12-lab: VirtualBox, with VBS turned off](docs/adr/0006-k12-lab-virtualization.md)
- [ADR-0007 — HTTPS on the VPS: Nginx's ACME module, rehearsed with Pebble](docs/adr/0007-https-acme-pebble.md)

Every command typed on a machine is kept in a **runbook**, so each one can be rebuilt without help: [VPS](docs/runbooks/vps.md) · [Mac](docs/runbooks/mac.md) · [debian-lab](docs/runbooks/debian-lab.md) · [k12-lab](docs/runbooks/k12-lab.md).

## Progress log

See [JOURNAL.md](JOURNAL.md) — one line per working session.

## Working rules

- Small steps: **one brick per session**.
- Everything is **versioned and documented**: one branch and one pull request per task, a commit and a push after each finished brick, merged within one or two days.
- **Security first**: no secrets in Git, no disabled TLS checks, least privilege.
- **Pinned versions**: Docker images pinned to a version (never `latest`), GitHub Actions pinned to a full commit SHA.
- **Nothing private on the internet**: admin services (Grafana, Prometheus, databases) listen on `127.0.0.1` only.
- **Two languages**: every Markdown file exists in English and French (`.fr.md`).

---

Author: **Victor Metral** — Lyon · License: [MIT](LICENSE)
