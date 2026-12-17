# Create a Non-Root Administrative User

## Purpose

Use a named account for routine administration instead of logging in directly as `root`.

The root account has unrestricted system privileges. A regular account with carefully controlled `sudo` access reduces routine exposure and improves accountability.

## Scope and assumptions

- Ubuntu Server 24.04 LTS.
- You currently have an account with permission to run `sudo`, or access through the provider console.
- Replace `deploy` with your chosen username.

## Step 1 — Inspect your current account

**Run on:** VPS

```bash
whoami
id
sudo -v
```

`sudo -v` checks whether your current account can authenticate for sudo. If it fails, use your provider's documented recovery or administrative process; do not try to bypass access controls.

## Step 2 — Create a named user

**Run on:** VPS

```bash
sudo adduser deploy
```

Replace `deploy` with the username you intend to use. Follow the prompts and choose a strong, unique password if the account's authentication policy requires one.

Do not put passwords in shell commands, scripts, chat messages, or repository files.

## Step 3 — Grant sudo access only if needed

**Run on:** VPS

```bash
sudo usermod -aG sudo deploy
```

This adds `deploy` to Ubuntu's `sudo` group. The `-a` option is important: it appends the group rather than replacing the user's other supplementary groups.

Only grant administrative privileges to people who need them.

## Step 4 — Install the user's SSH public key

Use the process in [SSH key authentication](../01-vps-provisioning/ssh-key-authentication.md). Ensure the public key is installed for the new user, not only for the original account.

If copying an existing authorized key, verify that you are copying the public key and preserve any existing authorized keys. Do not copy or expose the private key.

## Step 5 — Test the new account in a second terminal

**Run on:** Local machine

```bash
ssh deploy@YOUR_SERVER_IP
```

For a non-standard port:

```bash
ssh -p YOUR_SSH_PORT deploy@YOUR_SERVER_IP
```

Replace the placeholders. Authenticate using the configured method.

## Step 6 — Verify identity and sudo

**Run on:** VPS, in the new user's session

```bash
whoami
id
sudo -v
sudo whoami
```

The final command should print `root` after successful sudo authentication. This confirms that the account can elevate privileges when required.

## Step 7 — Keep the original access until verified

Do not delete, lock, or remove sudo access from the provider-created account until all of these are true:

- The new account can log in.
- The new account has the intended SSH key.
- Sudo works when required.
- Provider recovery access is available.
- Any automation or other administrators have been accounted for.

## Troubleshooting

- **User already exists:** Inspect with `id deploy` before changing anything.
- **Sudo says user is not in sudoers:** Re-check group membership and start a new login session. Use the provider console if the account cannot administer itself.
- **SSH permission denied:** Verify the username, public key, home directory ownership, and `.ssh` permissions.

## Verification checklist

- [ ] A named non-root account exists.
- [ ] Administrative access is limited to authorized users.
- [ ] SSH login works for the new account.
- [ ] Sudo works as intended.
- [ ] Original recovery access remains available.
