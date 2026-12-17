# SSH Hardening

## Purpose

Reduce avoidable SSH exposure while preserving a tested way to administer the VPS.

SSH hardening can lock you out if performed carelessly. Keep an existing session open and confirm provider console access before changing configuration.

## Scope and assumptions

- Ubuntu Server 24.04 LTS.
- You can log in with an SSH key using the intended non-root account.
- You know the actual SSH listening port.
- You have tested provider console or rescue access.

## Step 1 — Confirm the active SSH connection

**Run on:** VPS

```bash
whoami
printf 'SSH_CONNECTION=%s\n' "$SSH_CONNECTION"
```

The `SSH_CONNECTION` environment variable, when present, includes connection details for the current session. Do not publish its output; it can reveal IP addresses and ports.

Inspect listening sockets:

```bash
sudo ss -tlnp | grep ssh
```

Confirm the actual port. Do not assume it is `22`.

## Step 2 — Back up SSH configuration

**Run on:** VPS

```bash
sudo cp -a /etc/ssh/sshd_config "/etc/ssh/sshd_config.backup.$(date +%Y%m%d-%H%M%S)"
```

This creates a timestamped backup of the main configuration file. If you edit included files under `/etc/ssh/sshd_config.d/`, back those up too.

## Step 3 — Inspect included configuration

**Run on:** VPS

```bash
sudo grep -nE '^(Include|Port|PermitRootLogin|PubkeyAuthentication|PasswordAuthentication|KbdInteractiveAuthentication|AllowUsers|AllowGroups)' /etc/ssh/sshd_config
sudo ls -la /etc/ssh/sshd_config.d/
```

OpenSSH may include additional configuration files. Cloud-init or provider tooling may manage some of them. Understand the effective configuration before editing.

## Step 4 — Inspect effective settings

**Run on:** VPS

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|allowusers|allowgroups) '
```

This reports effective settings for the daemon's current configuration. Match the result against your intended access policy.

## Step 5 — Plan the desired policy

A common baseline for a server administered with tested SSH keys is:

- Public-key authentication enabled.
- Direct root login disabled.
- Password authentication disabled only after key login has been proven.
- Only intended users or groups allowed, if an allow-list is maintained.
- The SSH port explicitly documented and permitted by all relevant firewalls.

Do not blindly paste a generic configuration block. Existing settings, included files, PAM, identity management, cloud-init, and organizational requirements can change the correct configuration.

`PermitRootLogin no` prevents direct root SSH login; it does not remove the root account or prevent authorized sudo use.

## Step 6 — Edit the correct configuration

**Run on:** VPS

Use a text editor to modify the appropriate file after understanding include order and provider management:

```bash
sudoedit /etc/ssh/sshd_config
```

If a drop-in file is appropriate for your system, use a clearly named file in `/etc/ssh/sshd_config.d/`. Do not create conflicting duplicate settings without checking how OpenSSH applies them.

If changing the SSH port, first plan and apply the matching provider firewall and host firewall rules. Keep the old port allowed until the new port is confirmed working.

## Step 7 — Validate before reloading

**Run on:** VPS

```bash
sudo sshd -t
```

No output normally indicates that the syntax check passed. If it reports an error, do not reload; correct the configuration or restore the backup.

Inspect the effective settings again:

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication) '
```

## Step 8 — Reload SSH without closing your current session

**Run on:** VPS

```bash
sudo systemctl reload ssh
sudo systemctl status ssh --no-pager
```

Keep your existing session open.

## Step 9 — Test a second connection

**Run on:** Local machine, in a new terminal

```bash
ssh -i PATH_TO_PRIVATE_KEY -p YOUR_SSH_PORT YOUR_USERNAME@YOUR_SERVER_IP
```

Use the correct key path, port, username, and address. Confirm you can log in and run the commands you need.

Only after the new connection succeeds should you consider closing the original session.

## Recovery

If the new connection fails:

1. Keep the original session open if it still works.
2. Inspect `sudo sshd -t` and service logs.
3. Restore the known-good configuration backup if necessary.
4. Validate with `sshd -t`.
5. Reload SSH.
6. If remote access is lost, use the provider console or rescue process.

## Important cautions

- Do not disable password or keyboard-interactive authentication until key login is verified and your access policy is understood.
- Do not assume every account can use the same key.
- Do not change the SSH port as a substitute for authentication and firewall controls.
- Do not lock or delete the only working administrative account.
- Avoid exposing SSH to the internet if a suitable private management network or VPN is available.

## Verification checklist

- [ ] Intended non-root account can log in with a key.
- [ ] Effective SSH settings match the intended policy.
- [ ] `sshd -t` passes.
- [ ] SSH service is healthy after reload.
- [ ] A second connection succeeds.
- [ ] Provider recovery access is known.
