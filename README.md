# VPS Deployment Playbook

### From Zero to Production.

An open-source, community-driven handbook for deploying, securing, monitoring, maintaining, and scaling applications on Virtual Private Servers (VPS).

Whether you are deploying your first website or designing infrastructure for a production service, this project aims to make every step understandable and reproducible. Guides include prerequisites, commands, explanations, expected results, verification steps, troubleshooting, and rollback or recovery considerations.

> **Project status:** Early development. Guides are being added and tested incrementally. Always review commands and adapt them to your provider, operating-system version, application, and security requirements before using them on a production server.

## Our mission

Deploying an application should not depend on scattered tutorials or unexplained commands. We want developers to understand what they are doing, why each step matters, and how to verify that it worked.

**No skipped steps. No unexplained commands. Practical engineering knowledge.**

## Who is this for?

- Beginners learning Linux, VPS hosting, and their first deployment.
- Frontend developers publishing static sites and frontend applications.
- Backend and full-stack developers deploying APIs and databases.
- DevOps and platform engineers improving their infrastructure skills.
- Open-source contributors who want to share tested deployment knowledge.

## Learning paths

| Path | What you will learn |
|---|---|
| 00 — Getting started | VPS concepts, provider selection, resource planning, terminology |
| 01 — VPS provisioning | Creating a server, selecting an OS, connecting for the first time |
| 02 — Linux fundamentals | Filesystem, commands, users, permissions, packages, processes, services |
| 03 — Server security | Non-root administration, SSH hardening, firewall, updates, secrets |
| 04 — Domain and networking | DNS, records, ports, protocols, routing |
| 05 — Web servers | Nginx, Caddy, reverse proxies, virtual hosts |
| 06 — SSL and HTTPS | TLS, Let's Encrypt, certificate renewal |
| 07 — Runtime environments | Node.js, Python, PHP, Java, process managers |
| 08 — Databases | MongoDB, PostgreSQL, MySQL, Redis, backup and restore |
| 09 — Application deployment | React, Next.js, Node.js, Fastify, MERN, TypeScript |
| 10 — Containers | Docker, Compose, networks, volumes, image security |
| 11 — CI/CD | GitHub Actions, automated tests, deployment, rollback |
| 12 — Monitoring | Metrics, logs, uptime, Prometheus, Grafana, OpenTelemetry |
| 13 — Backup and recovery | Backup strategy, off-site copies, disaster recovery |
| 14 — Performance and scaling | Caching, capacity planning, load balancing, scaling |
| 15 — Advanced infrastructure | Multiple VPS instances, Terraform, Ansible, high availability |
| 16 — CDN and edge security | Cloudflare, caching, WAF, DDoS concepts |
| 17 — Maintenance and troubleshooting | Routine maintenance, incidents, common failures |
| 18 — Real-world projects | Complete deployments from a clean server to a verified service |

Start with [Getting Started](docs/00-getting-started/README.md), then follow the numbered learning paths.

## Repository structure

```text
vps-deployment-playbook/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── workflows/
│   └── PULL_REQUEST_TEMPLATE.md
├── architectures/
│   ├── diagrams/
│   ├── single-vps/
│   ├── dockerized-vps/
│   ├── multi-vps/
│   └── high-availability/
├── configs/
│   ├── docker/
│   ├── fail2ban/
│   ├── nginx/
│   ├── systemd/
│   └── ufw/
├── docs/
│   ├── 00-getting-started/
│   ├── 01-vps-provisioning/
│   ├── 02-linux-fundamentals/
│   ├── 03-server-security/
│   ├── 04-domain-and-networking/
│   ├── 05-web-server/
│   ├── 06-ssl-and-https/
│   ├── 07-runtime-environments/
│   ├── 08-database-deployment/
│   ├── 09-application-deployment/
│   ├── 10-docker-and-containers/
│   ├── 11-ci-cd-and-automation/
│   ├── 12-monitoring-and-observability/
│   ├── 13-backups-and-disaster-recovery/
│   ├── 14-performance-and-scaling/
│   ├── 15-advanced-infrastructure/
│   ├── 16-cloudflare-and-cdn/
│   ├── 17-maintenance-and-troubleshooting/
│   └── 18-real-world-projects/
├── examples/
├── resources/
├── scripts/
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

The tree is the intended project layout. Some directories will be added as their guides and tested examples are contributed.

## Documentation standard

Every technical guide should include, where relevant:

1. **Purpose** — what the task accomplishes and when to use it.
2. **Scope and assumptions** — tested OS, versions, provider-specific details, and what is not covered.
3. **Prerequisites** — required access, tools, knowledge, and resources.
4. **Architecture or context** — how the components fit together.
5. **Commands and configuration** — complete, ordered steps with execution location.
6. **Explanation** — what each important command or setting changes.
7. **Expected result** — what success looks like.
8. **Verification** — how to confirm the service or configuration works.
9. **Troubleshooting** — likely failures and safe diagnostic steps.
10. **Security and recovery** — risks, backup, rollback, and recovery notes.

Use labels such as **Local machine**, **VPS**, and **Provider dashboard** so readers know where to run each step. Never include real credentials, private keys, tokens, or personal server addresses.

## Supported environments

The initial learning path uses **Ubuntu Server 24.04 LTS** as its primary example. Commands may differ on other distributions and versions. Provider dashboards also differ; provider-specific instructions must be clearly labelled and must not be presented as universal.

## Before using a guide on production

- Read the whole guide before running commands.
- Confirm the OS version and current SSH port.
- Keep an existing administrative session open while changing SSH or firewall settings.
- Take a provider snapshot or verified backup before risky changes.
- Understand commands that delete, overwrite, expose, or restart resources.
- Do not paste secrets into shell history, issues, pull requests, or logs.
- Test recovery procedures; a backup that has never been restored is not a proven recovery plan.

## Contributing

Contributions from developers at every experience level are welcome. You can improve explanations, test commands, report outdated instructions, add diagrams, or write a new guide.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## Security

Do not publish credentials, private keys, access tokens, real customer data, or exploitable details about a system you do not own or have permission to test. See [SECURITY.md](SECURITY.md) for reporting guidance.

## License

This project is licensed under the [MIT License](LICENSE), unless a particular file or directory states otherwise. Third-party trademarks, documentation, and assets remain the property of their respective owners.

## Maintainers

Maintained by [Haseeb-MernStack](https://github.com/Haseeb-MernStack) with contributions from the open-source community.

If this playbook helps you, consider starring the repository, sharing a correction, or contributing a tested improvement.
