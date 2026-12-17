# Linux Troubleshooting Basics

## Purpose

Use a repeatable process to diagnose common server problems without making the situation worse.

## A safe diagnostic sequence

1. Identify the symptom and when it began.
2. Confirm whether the problem affects one service or the whole server.
3. Check provider status and recent changes.
4. Inspect system resources.
5. Inspect the relevant service status and logs.
6. Check networking and listening ports.
7. Make one controlled change at a time.
8. Verify and document the result.

## Useful commands

```bash
# OS and kernel
cat /etc/os-release
uname -r

# Load and uptime
uptime

# Memory and disk
free -h
df -h

# Processes
ps aux
top

# Failed systemd units
systemctl --failed

# Listening sockets
sudo ss -tulpn

# Recent system logs
sudo journalctl -p warning --since "30 minutes ago"
```

## Common symptoms

### Disk is full

Inspect `df -h`, then use targeted `du` commands to identify the relevant directory. Check log rotation and application retention policies. Do not remove database files or unknown files.

### Service will not start

Run `systemctl status SERVICE_NAME` and `journalctl -u SERVICE_NAME`. Check the service's configuration validation command and recent edits.

### High memory usage

Use `free -h` and `top` to identify processes. Check for memory leaks, workload changes, and service limits before restarting processes.

### Cannot connect over SSH

Check provider server status, the configured SSH port, provider firewall, server firewall, and SSH service through the recovery console. Avoid changing several access controls at once.

## Incident discipline

For production incidents, preserve relevant logs, record timestamps, avoid destructive experiments, communicate impact, and follow the organization's incident process. Redact sensitive values before sharing diagnostic output.
