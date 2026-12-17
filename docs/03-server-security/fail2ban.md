# Install and Configure Fail2ban

## Purpose

Understand how Fail2ban can temporarily ban source addresses that repeatedly trigger configured authentication or service log patterns.

Fail2ban is a defensive control, not a replacement for SSH keys, strong authentication, patching, firewall policy, or monitoring.

## Scope and assumptions

- Ubuntu Server 24.04 LTS.
- SSH service is installed and working.
- You have sudo access and provider recovery access.
- Your SSH service name and log backend are confirmed.

## Step 1 — Install the package

**Run on:** VPS

```bash
sudo apt update
sudo apt install fail2ban
```

Review package changes before confirming.

## Step 2 — Enable and inspect the service

```bash
sudo systemctl enable --now fail2ban
sudo systemctl status fail2ban --no-pager
```

## Step 3 — Inspect the available configuration

```bash
sudo fail2ban-client -V
sudo fail2ban-client status
```

Fail2ban packages commonly provide configuration under `/etc/fail2ban/`. Avoid editing the vendor-managed `jail.conf` directly. Local overrides should normally be placed in `jail.local` or a suitable file under `jail.d/`.

## Step 4 — Review the SSH jail

Before enabling or changing an SSH jail, confirm:

- The SSH service name.
- The actual listening port.
- The log backend and log availability.
- Whether the server uses systemd journal or file-based authentication logs.
- Whether trusted administration addresses need an allow-list.

The correct jail settings vary by OS image and logging configuration. Do not copy an unverified filter or backend configuration from another distribution.

## Step 5 — Validate configuration

After making a reviewed local configuration change:

```bash
sudo fail2ban-client -t
```

If validation fails, correct the configuration before restarting the service.

## Step 6 — Restart and inspect

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status
sudo journalctl -u fail2ban --since "15 minutes ago"
```

If an SSH jail is enabled, inspect it by its configured jail name:

```bash
sudo fail2ban-client status sshd
```

The jail may have a different name or may not be enabled. Use the actual configured name.

## Unban an address

Only unban an address when you have verified that it is legitimate and understand why it was banned:

```bash
sudo fail2ban-client set sshd unbanip SOURCE_IP
```

Replace the jail name and address with verified values.

## Troubleshooting

- **Jail not found:** Check enabled jail names with `fail2ban-client status`.
- **No failures detected:** Confirm the service logs are available and match the jail's configured backend and filters.
- **Legitimate administrator banned:** Use provider console or an already-open trusted session to inspect and correct the issue.

## Security note

Do not use overly aggressive thresholds without considering shared NAT addresses, office networks, automated deployments, and legitimate administrators. Bans can affect multiple people behind one public IP.
