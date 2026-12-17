# Choosing VPS Resources

## Purpose

Estimate a starting server size without pretending there is one correct plan for every application.

## Resource considerations

### CPU

Consider concurrent requests, build processes, background jobs, image processing, and database workloads. A small static site and a busy API have very different CPU needs.

### RAM

Account for the operating system, web server, application processes, database, cache, monitoring agents, and temporary deployment/build activity. Avoid planning to consume all available RAM under normal load.

### Storage

Estimate:

- Operating-system and package space.
- Application releases and dependencies.
- Database data and indexes.
- Uploaded files.
- Logs and temporary files.
- Local backup staging, if used.

Prefer storing important backups outside the same VPS. A disk failure or compromised server can affect local backups too.

### Network

Estimate expected traffic, response sizes, file downloads, and external API usage. Confirm the provider's transfer and bandwidth policies.

## Start with measurement

If possible, deploy to a modest test environment, measure actual CPU, memory, storage, and network usage, then adjust. Monitor peak and sustained usage rather than relying only on averages.

Useful Linux commands after provisioning include:

```bash
# CPU and system summary
lscpu

# Memory usage
free -h

# Filesystem capacity
df -h

# Block devices
lsblk

# Current load and processes
uptime
top
```

These commands inspect the server; they do not benchmark the maximum capacity of the VPS.

## Important

A bigger VPS does not fix inefficient queries, memory leaks, missing indexes, or unbounded background jobs. Measure the application and identify the bottleneck before scaling.
