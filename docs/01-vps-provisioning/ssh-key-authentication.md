# SSH Key Authentication

## Purpose

Create an SSH key pair on your local computer and configure the VPS to accept the public key.

## How key authentication works

An SSH key pair contains:

- **Private key:** Kept on your local computer. Never upload, email, commit, or share it.
- **Public key:** Installed on the server in the account's `~/.ssh/authorized_keys` file.

The SSH client proves possession of the private key without sending the private key to the server.

## Step 1 — Check for an existing key

**Run on:** Local machine

Linux or macOS:

```bash
ls -la ~/.ssh
```

Windows PowerShell:

```powershell
Get-ChildItem $env:USERPROFILE\.ssh
```

If you already have a suitable key, you may use it. Do not overwrite an existing private key unless you understand what depends on it.

## Step 2 — Generate an Ed25519 key

**Run on:** Local machine

Linux, macOS, or Windows PowerShell with OpenSSH:

```bash
ssh-keygen -t ed25519 -a 64 -C "your-device-label"
```

When prompted, accept the default path or choose a documented path. Set a strong passphrase. A passphrase protects the private key if the file is copied.

This creates a private key and a public key, commonly:

- `~/.ssh/id_ed25519`
- `~/.ssh/id_ed25519.pub`

On Windows, the default directory is usually `%USERPROFILE%\.ssh`.

## Step 3 — Display the public key

**Run on:** Local machine

Linux or macOS:

```bash
cat ~/.ssh/id_ed25519.pub
```

Windows PowerShell:

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

Copy the entire single-line public key. It usually begins with `ssh-ed25519`.

**Never display or share the file without `.pub`.** That is the private key.

## Step 4 — Install the public key

Choose one of the following methods.

### Method A — Provider dashboard

**Run on:** Provider dashboard

If the provider supports SSH key management, add the public key there and attach it to the VPS or account according to the provider's current instructions.

### Method B — `ssh-copy-id`

**Run on:** Local Linux or macOS machine

If password login is enabled and `ssh-copy-id` is installed:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub YOUR_USERNAME@YOUR_SERVER_IP
```

For a non-standard SSH port:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p YOUR_SSH_PORT YOUR_USERNAME@YOUR_SERVER_IP
```

### Method C — Manual installation

Use this if you have an existing SSH session and the provider did not install the key.

**Run on:** VPS, logged in as the account that should receive the key

Create the SSH directory and set restrictive permissions:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Open the authorized keys file:

```bash
nano ~/.ssh/authorized_keys
```

Paste the public key as one complete line, save, and exit. Then run:

```bash
chmod 600 ~/.ssh/authorized_keys
```

Ensure the file and directory are owned by the account:

```bash
chown -R "$USER":"$(id -gn)" ~/.ssh
```

Do not replace an existing `authorized_keys` file blindly; it may contain keys used by other administrators or automation.

## Step 5 — Test key login in a second terminal

Keep your existing SSH session open.

**Run on:** Local machine, in a new terminal

```bash
ssh -i ~/.ssh/id_ed25519 YOUR_USERNAME@YOUR_SERVER_IP
```

For a non-standard port:

```bash
ssh -i ~/.ssh/id_ed25519 -p YOUR_SSH_PORT YOUR_USERNAME@YOUR_SERVER_IP
```

On Windows, use the equivalent key path, for example:

```powershell
ssh -i "$env:USERPROFILE\.ssh\id_ed25519" YOUR_USERNAME@YOUR_SERVER_IP
```

Enter the key passphrase if requested. Confirm that you can log in successfully.

## Step 6 — Optional SSH client configuration

**Run on:** Local machine

You can create or edit `~/.ssh/config` (Windows: `$env:USERPROFILE\.ssh\config`) to avoid repeating connection options:

```sshconfig
Host my-vps
    HostName YOUR_SERVER_IP
    User YOUR_USERNAME
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    Port 22
```

Replace the placeholders. If the server uses another port, update `Port`.

Connect with:

```bash
ssh my-vps
```

## Step 7 — Only then consider disabling password login

Do not do this until all of the following are true:

- You successfully logged in using the key from a second terminal.
- You know which account and SSH port are in use.
- You have provider console or rescue access.
- You have reviewed the impact on other administrators and automation.

Ubuntu commonly uses OpenSSH server configuration under `/etc/ssh/sshd_config` and `/etc/ssh/sshd_config.d/`. Effective settings may be affected by included files and cloud-init/provider configuration.

Before changing SSH configuration, back up the relevant files and inspect the effective configuration:

```bash
sudo sshd -t
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|permitrootlogin|port) '
```

Edit the appropriate configuration file according to your system's configuration. Do not assume a setting in one file overrides all included files.

After editing, validate before reloading:

```bash
sudo sshd -t
```

If validation succeeds, reload the service:

```bash
sudo systemctl reload ssh
```

Keep the original session open and test a new key-based connection before closing it. If the new connection fails, use the still-open session or provider console to revert the change.

**Important:** Do not copy a generic SSH-hardening snippet without understanding existing cloud-init, provider, and administrator access requirements.

## Troubleshooting

Use verbose client output to diagnose authentication:

```bash
ssh -v -i ~/.ssh/id_ed25519 YOUR_USERNAME@YOUR_SERVER_IP
```

On the VPS, inspect SSH service status and logs:

```bash
sudo systemctl status ssh
sudo journalctl -u ssh --since "15 minutes ago"
```

Do not publish verbose logs without checking them for usernames, IP addresses, hostnames, and other private details.

## Security checklist

- [ ] Private key is stored only on trusted local devices.
- [ ] Private key has a strong passphrase.
- [ ] Public key is installed for the intended user.
- [ ] `.ssh` directory permission is `700`.
- [ ] `authorized_keys` permission is `600`.
- [ ] Key login was tested in a second terminal.
- [ ] Recovery console access is known.
- [ ] Password login was not disabled prematurely.
