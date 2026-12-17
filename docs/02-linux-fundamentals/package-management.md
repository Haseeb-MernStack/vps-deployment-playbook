# Package Management with APT

## Purpose

Understand how Ubuntu installs, updates, upgrades, and removes software using APT.

## Refresh package indexes

**Run on:** Ubuntu VPS

```bash
sudo apt update
```

This downloads package metadata from configured repositories. It does not itself upgrade installed packages.

## Search for a package

```bash
apt search nginx
```

## View package details

```bash
apt show nginx
```

## Install a package

```bash
sudo apt install nginx
```

Review the package manager's proposed changes before confirming. Add `-y` only when you intentionally want to accept the prompts automatically.

## Check installed package version

```bash
apt policy nginx
```

## Upgrade installed packages

```bash
sudo apt upgrade
```

For production systems, plan upgrades, review changes, test where possible, and schedule reboots when required. Do not blindly automate major or disruptive upgrades.

## Remove a package

```bash
sudo apt remove PACKAGE_NAME
```

Replace the placeholder with the exact package name. `remove` normally leaves package configuration files; `purge` removes package configuration too. Understand dependencies before removing packages.

## Inspect configured repositories

```bash
grep -R --no-filename -h '^[^#].*' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

Review repository sources carefully. Only add repositories from sources you trust and understand.

## Troubleshooting

If APT reports a lock, another package-management process may be active. Check processes and wait for legitimate work to finish. Do not delete lock files to force APT to run.
