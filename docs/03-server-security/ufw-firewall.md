# Configure UFW Firewall on Ubuntu

## Purpose

Use Ubuntu's Uncomplicated Firewall (UFW) to define which incoming connections the VPS accepts.

A firewall is one layer of security. It does not replace application authentication, secure configuration, patching, or provider-level network controls.

## Scope and assumptions

- Ubuntu Server 24.04 LTS.
- You have sudo access.
- You know the actual SSH port.
- Provider firewall rules, if any, are understood.
- You have provider console access.

## Critical lockout warning

**Before enabling UFW, allow the actual SSH port.** If you use a custom port, allowing only port 22 can lock you out.

Keep your current SSH session open and test a second connection after enabling the firewall.

## Step 1 — Check current status and rules

**Run on:** VPS

```bash
sudo ufw status verbose
sudo ufw status numbered
```

If UFW is already active, inspect existing rules before changing them. Do not reset a firewall you did not configure without understanding its purpose.

## Step 2 — Set default policies on a new, intentionally configured host

**Run on:** VPS

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

This blocks unsolicited incoming traffic by default and allows outgoing traffic by default. Some environments need different egress policies; follow your organization's network design.

## Step 3 — Allow SSH

**Run on:** VPS

For the default SSH port:

```bash
sudo ufw allow 22/tcp
```

For a custom SSH port, replace the example:

```bash
sudo ufw allow YOUR_SSH_PORT/tcp
```

Do not run both blindly. Allow the port on which SSH is actually listening and ensure the provider firewall also permits it.

## Step 4 — Allow web traffic when you are ready to serve a website

**Run on:** VPS

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Port 80 is commonly used for HTTP and certificate validation; port 443 is commonly used for HTTPS. Do not open ports for services that should not be publicly reachable.

## Step 5 — Review rules before enabling

```bash
sudo ufw show added
sudo ufw status verbose
```

Confirm that the SSH port is allowed and that only required public services are exposed.

## Step 6 — Enable UFW

**Run on:** VPS

```bash
sudo ufw enable
```

Read the warning and confirm only after checking the SSH rule and recovery access.

## Step 7 — Verify from the server and a second terminal

**Run on:** VPS

```bash
sudo ufw status numbered
sudo ss -tulpn
```

**Run on:** Local machine, in a second terminal

```bash
ssh -p YOUR_SSH_PORT YOUR_USERNAME@YOUR_SERVER_IP
```

Do not close the original connection until the new one succeeds.

## Managing rules

Delete a rule by its current number:

```bash
sudo ufw status numbered
sudo ufw delete RULE_NUMBER
```

Rule numbers can change after deletion. Re-run `status numbered` before deleting another rule.

To allow a service profile, first inspect available profiles:

```bash
sudo ufw app list
sudo ufw app info 'Nginx Full'
```

Only use a profile after confirming what ports it opens.

## Troubleshooting

- **SSH connection timed out:** Check provider firewall, UFW rules, actual SSH port, and server status through the provider console.
- **Website unreachable:** Confirm Nginx or the application is listening, then inspect UFW and provider network rules.
- **Unexpected open port:** Use `ss -tulpn` to identify the listener and decide whether it should be publicly reachable.

## Security note

Database ports such as MongoDB `27017`, PostgreSQL `5432`, MySQL `3306`, and Redis `6379` should not normally be exposed to the public internet. Prefer loopback binding or private networking and explicit access controls.

## Verification checklist

- [ ] Existing firewall rules were reviewed.
- [ ] Actual SSH port is allowed.
- [ ] Only required application ports are allowed.
- [ ] UFW status is active and expected.
- [ ] A second SSH connection succeeds.
- [ ] Provider firewall rules are consistent.
