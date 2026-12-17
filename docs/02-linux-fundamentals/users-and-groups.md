# Linux Users and Groups

## Purpose

Understand Linux user accounts and groups, and why services should not routinely run with root privileges.

## Inspect the current identity

**Run on:** VPS

```bash
whoami
id
groups
```

## Inspect user records

```bash
getent passwd
getent group
```

These commands query the system's configured account databases. Do not edit `/etc/passwd`, `/etc/shadow`, or `/etc/group` manually unless following a carefully reviewed recovery procedure.

## Create a regular user

**Run on:** VPS, from an account authorized to administer users

Replace `deploy` with a username you have chosen:

```bash
sudo adduser deploy
```

Follow the prompts. Use a strong, unique password if the account's authentication policy requires one. Do not share it or put it in a script.

## Grant administrative sudo access (only if required)

On Ubuntu, users in the `sudo` group can run commands with elevated privileges:

```bash
sudo usermod -aG sudo deploy
```

The `-aG` options append the user to the supplementary group. Omitting `-a` can remove other supplementary group memberships.

The user may need to log out and back in for the new group membership to apply.

## Verify

```bash
id deploy
groups deploy
```

## Principle of least privilege

Give each person and service only the permissions it needs. A deployment account may need access to application files but should not automatically own the entire operating system. Database processes should use their service accounts and not run as root.

Do not disable or delete the provider's initial account until you have tested the replacement account and confirmed recovery access.
