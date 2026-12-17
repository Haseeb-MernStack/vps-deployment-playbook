# Understanding the Linux Filesystem

## Purpose

Understand the main directories in a Linux system and where application files, configuration, logs, and runtime data commonly live.

Linux uses a single directory tree beginning at `/` (the root directory). Additional disks and filesystems are mounted into this tree.

## Common directories

| Path | Typical purpose |
|---|---|
| `/` | Root of the filesystem hierarchy |
| `/home` | Home directories for regular users |
| `/root` | Root user's home directory |
| `/etc` | System-wide configuration |
| `/var` | Variable data such as logs, caches, and spool files |
| `/var/log` | System and application logs |
| `/var/lib` | Persistent state maintained by services |
| `/usr` | Installed user-space programs, libraries, and shared data |
| `/opt` | Optional third-party application software |
| `/tmp` | Temporary files; contents may be removed automatically |
| `/run` | Runtime state, commonly cleared at boot |
| `/dev` | Device files |
| `/proc` | Virtual filesystem exposing process and kernel information |
| `/sys` | Kernel and device information |
| `/mnt` | Common mount point for temporary mounts |
| `/media` | Common mount point for removable media |

Actual application layouts vary. Follow the package or service's documented file locations rather than moving system files arbitrarily.

## Inspect directories

**Run on:** VPS

```bash
pwd
ls
ls -la
ls -lah /
```

- `pwd` prints the current working directory.
- `ls` lists directory contents.
- `-l` uses a detailed listing.
- `-a` includes hidden entries.
- `-h` displays human-readable sizes where applicable.

## Navigate

```bash
cd /etc
pwd
cd ~
pwd
cd -
```

- `cd /etc` changes to `/etc`.
- `cd ~` changes to your home directory.
- `cd -` returns to the previous directory.

## Absolute and relative paths

An absolute path starts at `/`, such as `/etc/ssh/sshd_config`. A relative path is interpreted from the current directory, such as `./config.json` or `../logs`.

## Important warning

Do not delete files from `/etc`, `/var/lib`, `/usr`, or other system directories because they look unfamiliar. Identify the owning package or service and understand the effect before changing system-managed files.
