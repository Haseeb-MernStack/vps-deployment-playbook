# Disk and Memory Management

## Purpose

Inspect disk capacity, storage use, memory, and system load before diagnosing performance problems.

## Filesystem capacity

```bash
df -h
```

Shows filesystem size, used space, available space, and mount points.

## Directory usage

```bash
sudo du -xhd1 /var 2>/dev/null | sort -h
```

This estimates usage one directory level below `/var` without crossing filesystem boundaries. It may take time on large filesystems.

## Block devices

```bash
lsblk
```

Lists block devices and mount points.

## Memory

```bash
free -h
```

Linux uses otherwise available memory for caches. The `available` column is often more useful than looking only at the `free` column.

## Load and uptime

```bash
uptime
```

Load averages are not CPU percentages. Interpret them alongside CPU count and actual process activity.

## Processes by resource use

```bash
top
```

## Safe diagnostic approach

1. Record the current symptoms and time.
2. Inspect `df -h`, `free -h`, `uptime`, and `top`.
3. Identify the specific filesystem or process consuming resources.
4. Check service logs.
5. Make a targeted change only after understanding the cause.
6. Verify the result and record the change.

Do not delete logs, database files, or unknown files just to free disk space. Use log rotation and application-specific cleanup procedures.
