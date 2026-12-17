# Configure Automatic Security Updates

## Purpose

Understand Ubuntu's unattended-upgrades mechanism and configure automatic installation of eligible updates where appropriate.

Automatic updates reduce the time systems remain exposed to known vulnerabilities, but they still require monitoring, maintenance planning, and testing.

## Scope and assumptions

- Ubuntu Server 24.04 LTS.
- You have sudo access.
- You understand your application's maintenance and restart requirements.

## Step 1 — Install the package

**Run on:** VPS

```bash
sudo apt update
sudo apt install unattended-upgrades
```

## Step 2 — Inspect the configuration

```bash
sudo cat /etc/apt/apt.conf.d/20auto-upgrades
```

If the file exists, inspect its current values before changing it. Do not overwrite an existing organization's patch-management policy.

## Step 3 — Enable the standard automatic update schedule

On a standalone Ubuntu server where this is the intended policy, run:

```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

Follow the interactive prompt. Confirm that the resulting configuration matches your intended maintenance policy.

## Step 4 — Inspect allowed origins

```bash
sudo grep -R "Allowed-Origins" /etc/apt/apt.conf.d/
```

Ubuntu release and repository configuration affect which updates are eligible. Understand the configured origins rather than assuming every package or third-party repository is automatically covered.

## Step 5 — Inspect service and timer status

```bash
systemctl status apt-daily.timer apt-daily-upgrade.timer --no-pager
systemctl list-timers 'apt-daily*'
```

## Step 6 — Review logs

```bash
sudo journalctl -u unattended-upgrades --since "7 days ago"
```

Depending on configuration, additional logs may be written under `/var/log/unattended-upgrades/`.

## Reboots and application availability

Some updates require a reboot or service restart. Decide how reboots are detected, scheduled, communicated, and verified. Critical services may need a maintenance window and a tested rollback plan.

Do not assume automatic package installation means your application has been tested after the update.

## Verification checklist

- [ ] Update policy is understood.
- [ ] Allowed origins are appropriate.
- [ ] Timers are active as intended.
- [ ] Logs are reviewed periodically.
- [ ] Reboot and service-restart policy is documented.
- [ ] Backups and recovery procedures are tested.
