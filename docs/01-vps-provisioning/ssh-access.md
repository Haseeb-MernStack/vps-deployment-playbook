# Connecting to a VPS with SSH

## Purpose

Connect from your local computer to a remote Linux server using Secure Shell (SSH).

## Prerequisites

- A running VPS.
- Its public IP address or resolvable hostname.
- The correct SSH username.
- The SSH port (usually `22`, unless the provider or administrator changed it).
- Network access to that port.
- An authentication method configured by the provider or administrator.

## What is SSH?

SSH provides an encrypted connection for remote administration. It can authenticate users with passwords or cryptographic keys. This playbook recommends SSH key authentication and disabling password login only after key access has been tested and recovery access is confirmed.

## Step 1 — Check that the SSH client exists

**Run on:** Local machine

Windows PowerShell, macOS, or most Linux distributions:

```bash
ssh -V
```

On current Windows versions, OpenSSH Client is commonly available as an optional Windows capability. If the command is missing, install/enable the OpenSSH Client feature through Windows Settings or Microsoft's official documentation.

## Step 2 — Connect

**Run on:** Local machine

Replace the placeholders with the values supplied by your provider:

```bash
ssh YOUR_USERNAME@YOUR_SERVER_IP
```

For a non-standard port:

```bash
ssh -p YOUR_SSH_PORT YOUR_USERNAME@YOUR_SERVER_IP
```

Example using placeholders only:

```bash
ssh ubuntu@203.0.113.10
```

`203.0.113.0/24` is a documentation-only IP range. It is not a real server address.

The first connection may ask you to verify the server host-key fingerprint. Verify the fingerprint through your provider's console or another trusted channel before accepting it. Do not blindly accept an unexpected host-key change.

## Step 3 — Authenticate

Follow the authentication method configured for the account. If password authentication is enabled, enter the password at the prompt; the characters may not appear while typing.

Never put a password directly in the SSH command or in a script.

## Step 4 — Confirm the remote host

**Run on:** VPS

After connecting:

```bash
whoami
hostname
pwd
```

These commands show the remote account, hostname, and current directory.

## Step 5 — Disconnect

**Run on:** VPS session

```bash
exit
```

This closes the remote shell.

## Common errors

### Connection timed out

Possible causes: incorrect IP/port, provider firewall, server firewall, routing issue, or server not running. Check provider status and network rules.

### Connection refused

The host is reachable but the port is not accepting connections. Check whether the SSH service is running and listening on the expected port through the provider console.

### Permission denied

Check the username, authentication method, public-key installation, and server-side SSH policy. Do not repeatedly guess passwords.

### Host key verification failed

The saved host key differs from the server's presented key. This can happen after a rebuild, but it can also indicate interception or connecting to the wrong host. Verify the fingerprint out of band before changing your local known-hosts entry.

## Security rules

- Prefer key-based authentication.
- Keep your private key private.
- Use a unique key for important environments where practical.
- Keep an administrative recovery path.
- Do not disable password authentication until key login is proven in a second terminal.
- Do not change the SSH port or firewall rules without confirming the correct port is allowed.

## Next

Follow [SSH key authentication](ssh-key-authentication.md).
