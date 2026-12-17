# Server Security Updates

## Purpose

Establish a repeatable process for identifying, applying, and verifying security updates.

## Why updates matter

Operating systems, runtimes, web servers, databases, and application dependencies receive security fixes over time. Delayed patching can leave known vulnerabilities available to attackers.

## Step 1 — Inspect the OS release

**Run on:** VPS

```bash
cat /etc/os-release
```

Confirm that the release is within its supported maintenance lifecycle. Consult the distribution's official lifecycle documentation.

## Step 2 — Refresh package metadata

```bash
sudo apt update
```

## Step 3 — Review available upgrades

```bash
apt list --upgradable
```

Review the list and identify critical or disruptive updates. For production environments, follow a maintenance process and test changes in a representative environment when possible.

## Step 4 — Apply updates

```bash
sudo apt upgrade
```

Read the proposed package changes before confirming. Do not blindly automate distribution upgrades or package removals.

## Step 5 — Check reboot status

```bash
if [ -f /var/run/reboot-required ]; then
  echo "A reboot is required."
else
  echo "No reboot flag is present."
fi
```

If a reboot is required, schedule it according to the application's availability requirements. Confirm provider console access and backups first.

## Step 6 — Verify services after maintenance

After updates or a planned reboot, check relevant services:

```bash
systemctl --failed
systemctl status ssh --no-pager
```

Check application-specific services as well. Verify public endpoints from an external client and inspect logs for errors.

## Recommended maintenance record

Record:

- Date and time.
- Server and OS release.
- Packages updated.
- Reboot performed or deferred.
- Services checked.
- Verification results.
- Issues and rollback actions.

## Important

Security updates are only one part of vulnerability management. Also track application dependencies, container base images, third-party repositories, exposed services, credentials, and access permissions.
