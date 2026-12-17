# Essential Linux Commands

## Purpose

Learn common commands for navigating, inspecting, creating, copying, moving, searching, and diagnosing files on a Linux server.

All commands below are examples. Review paths before running commands that modify data.

## Navigation and inspection

```bash
pwd
ls -lah
cd /var/log
```

## Create files and directories

```bash
mkdir -p ~/playbook-lab
touch ~/playbook-lab/notes.txt
```

`mkdir -p` creates missing parent directories without failing if the target directory already exists. `touch` creates an empty file if it does not exist, or updates its timestamps.

## Read files

```bash
cat /etc/os-release
less /var/log/syslog
head -n 20 /etc/os-release
tail -n 50 /var/log/syslog
```

Use `less` for large files. Press `q` to exit.

Follow a changing log:

```bash
tail -f /var/log/syslog
```

Press `Ctrl+C` to stop following.

## Copy, move, and remove

```bash
cp ~/playbook-lab/notes.txt ~/playbook-lab/notes-copy.txt
mv ~/playbook-lab/notes-copy.txt ~/playbook-lab/archive.txt
```

For the lab only, remove the file you just created:

```bash
rm ~/playbook-lab/archive.txt
```

`rm` normally does not move files to a recycle bin. Verify the exact path before running it. Avoid examples such as `sudo rm -rf /some/path` unless a specific, reviewed procedure requires them.

## Search

```bash
grep -n "Ubuntu" /etc/os-release
find ~/playbook-lab -type f -name "*.txt"
```

- `grep` searches text.
- `find` searches filesystem entries.

## Disk and memory

```bash
df -h
du -sh ~/playbook-lab
free -h
```

`df` reports filesystem capacity. `du` estimates space used by a path. `free` reports memory and swap information.

## Network and ports

```bash
ip address
ip route
ss -tulpn
```

Use `sudo ss -tulpn` when process details require elevated privileges.

## Help

```bash
man ls
ls --help
```

Manual pages provide detailed command documentation. Press `q` to exit `man`.

## Practice lab

Create a small directory, write a file, inspect it, copy it, search for a word, and remove only the files you created:

```bash
mkdir -p ~/playbook-lab
printf 'VPS Deployment Playbook\n' > ~/playbook-lab/readme.txt
cat ~/playbook-lab/readme.txt
cp ~/playbook-lab/readme.txt ~/playbook-lab/readme-copy.txt
grep -n "Deployment" ~/playbook-lab/readme-copy.txt
rm ~/playbook-lab/readme-copy.txt
```

Verify the original remains:

```bash
ls -lah ~/playbook-lab
```
