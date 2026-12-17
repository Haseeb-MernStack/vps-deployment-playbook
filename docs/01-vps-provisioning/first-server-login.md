# First Server Login Checklist

## Purpose

Collect basic system information and confirm that the initial VPS is reachable and understandable before installing application software.

## Run on the VPS

```bash
# Current user
whoami

# Hostname
hostnamectl

# Operating system
cat /etc/os-release

# Kernel
uname -r

# Current directory
pwd

# IP addresses and routes
ip address
ip route

# Disk capacity
df -h

# Memory
free -h

# Uptime and load
uptime

# Listening TCP/UDP sockets
sudo ss -tulpn
```

## What to check

- The expected OS release is installed.
- You are using the intended account.
- The server has sufficient disk and memory for the planned learning tasks.
- You understand which ports are listening.
- You can connect through the provider's recovery console if required.

## Do not expose

Do not paste full system output into a public issue if it contains private IPs, hostnames, usernames, service names, or other infrastructure details. Redact sensitive values first.

## Next

Continue to [Linux fundamentals](../02-linux-fundamentals/README.md) and the server-security learning path.
