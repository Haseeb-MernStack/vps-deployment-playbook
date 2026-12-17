# Server Security

## Purpose

Build a safer baseline for an Ubuntu Server 24.04 LTS VPS before exposing application services to the internet.

Security is an ongoing process, not a one-time installation. Apply changes deliberately, keep a recovery route, test access from a second terminal, and document who administers the server.

## Scope and assumptions

- Ubuntu Server 24.04 LTS.
- You have authorized administrative access.
- You can access the provider's web console or rescue environment.
- SSH is already working.
- Commands are examples; inspect your server's existing configuration before changing it.

Provider images, cloud-init, included SSH configuration files, and existing firewall policies may differ. Do not assume a clean server.

## Recommended order

1. [Create a non-root administrative user](create-non-root-user.md)
2. [Harden SSH safely](ssh-hardening.md)
3. [Configure UFW](ufw-firewall.md)
4. [Install and configure Fail2ban](fail2ban.md)
5. [Enable automatic security updates](unattended-upgrades.md)
6. [Understand security updates](security-updates.md)
7. [Manage application secrets](secrets-management.md)
8. [Understand intrusion detection](intrusion-detection.md)
9. [Complete the security checklist](security-checklist.md)

## Before making changes

- Keep your current SSH session open.
- Confirm provider console access.
- Identify the actual SSH port.
- Take a provider snapshot if the server contains important data.
- Change one access-control area at a time.
- Verify access from a second terminal before closing the first session.

## Production note

This chapter is a baseline, not a complete security audit or compliance standard. Production systems may require centralized identity, endpoint monitoring, vulnerability management, audit logging, network segmentation, formal patch windows, and incident-response procedures.
