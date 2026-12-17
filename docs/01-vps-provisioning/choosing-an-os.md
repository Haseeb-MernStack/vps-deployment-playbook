# Choosing an Operating System

## Purpose

Choose a supported server operating system that fits the application and the maintenance skills available to you.

## Common choices

- **Ubuntu Server LTS:** Broad documentation and package ecosystem; used as the primary platform in this playbook.
- **Debian:** Stable general-purpose Linux distribution with a conservative package lifecycle.
- **Other distributions:** May be appropriate when required by an organization, application, or provider.

## Selection checklist

- Confirm the distribution and release are supported by your application and provider.
- Check the operating system's security-maintenance lifecycle.
- Prefer official provider images from the distribution publisher.
- Confirm the guide's commands match the selected distribution and release.
- Avoid mixing package-manager instructions from different distributions.

## Verify after first login

**Run on:** VPS

```bash
cat /etc/os-release
uname -a
```

`/etc/os-release` reports distribution metadata. `uname -a` reports kernel and system information.

Compare the output with the version stated in the guide before continuing.
