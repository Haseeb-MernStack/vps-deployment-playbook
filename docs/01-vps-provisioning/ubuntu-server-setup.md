# Ubuntu Server Initial Setup

## Purpose

Perform basic inspection and package updates on a newly provisioned Ubuntu Server 24.04 LTS VPS.

## Scope and assumptions

- Ubuntu Server 24.04 LTS.
- You can log in using the provider-supplied initial account.
- You have access to the provider recovery console.
- Commands are run in a remote SSH session unless labelled otherwise.

Do not run these commands on an unknown server or a system whose maintenance window and change process you do not control.

## Step 1 — Confirm the operating system

**Run on:** VPS

```bash
cat /etc/os-release
uname -r
```

Confirm the distribution and release match the guide.

## Step 2 — Inspect the current account

**Run on:** VPS

```bash
whoami
id
groups
```

These commands show the current username, user/group IDs, and group memberships.

## Step 3 — Inspect disk and memory

**Run on:** VPS

```bash
df -h
free -h
lsblk
uptime
```

Review available disk space, memory, block devices, and system load before making changes.

## Step 4 — Refresh package metadata

**Run on:** VPS

```bash
sudo apt update
```

This downloads current package indexes from the configured repositories. It does not upgrade installed packages.

## Step 5 — Install available updates

**Run on:** VPS

```bash
sudo apt upgrade
```

Review the package manager's proposed changes before confirming. On a new learning server, updates are usually expected, but production systems should follow a tested maintenance and reboot policy.

## Step 6 — Install basic diagnostic utilities

**Run on:** VPS

```bash
sudo apt install -y \
  ca-certificates \
  curl \
  wget \
  git \
  unzip \
  nano \
  vim \
  htop \
  dnsutils \
  lsof
```

These tools support certificate validation, downloads, source control, archive handling, editing, process inspection, DNS diagnostics, and open-file/socket inspection.

## Step 7 — Check whether a reboot is recommended

**Run on:** VPS

```bash
if [ -f /var/run/reboot-required ]; then
  echo "A reboot is required."
else
  echo "No reboot flag is present."
fi
```

If a reboot is required, schedule it appropriately. Before rebooting a remote server, confirm you have recovery access and that important services are configured to start automatically.

## Verification

```bash
sudo apt update
df -h
free -h
```

The package index refresh should complete without repository errors. Investigate errors rather than ignoring them.

## Troubleshooting

- **Could not resolve host:** Check DNS and provider networking.
- **Could not get lock:** Another package process may be running. Check with `ps aux | grep -E 'apt|dpkg'`; do not delete lock files while package management is active.
- **No space left on device:** Inspect `df -h` and logs before removing anything.
- **Repository errors:** Check system time, DNS, repository configuration, and Ubuntu release support.

## Next

Continue with [Linux fundamentals](../02-linux-fundamentals/README.md) and [SSH key authentication](ssh-key-authentication.md).
