# Linux Permissions and Ownership

## Purpose

Understand how Linux controls access to files and directories.

## Read permissions

Run:

```bash
ls -l
```

Example output:

```text
-rw-r--r-- 1 deploy deploy 120 Dec 17 10:00 notes.txt
```

The permission characters describe access for the owner, group, and others.

- `r` means read.
- `w` means write.
- `x` means execute (or directory traversal for directories).
- `-` means the permission is not granted.

## Numeric permissions

Each permission has a numeric value:

- Read = 4
- Write = 2
- Execute = 1

Common examples:

| Mode | Meaning |
|---|---|
| `644` | Owner read/write; group and others read |
| `600` | Owner read/write only |
| `755` | Owner full access; group and others read/execute |
| `700` | Owner full access only |
| `750` | Owner full access; group read/execute; others no access |

## Change permissions

Create a practice file first:

```bash
mkdir -p ~/permissions-lab
touch ~/permissions-lab/example.txt
chmod 600 ~/permissions-lab/example.txt
ls -l ~/permissions-lab/example.txt
```

## Change ownership

`chown` changes file ownership. Use it only when you know which user and group should own the target:

```bash
sudo chown deploy:deploy /path/to/application-file
```

Replace the placeholder with a real, verified path. Do not recursively change ownership of system directories.

## Directory permissions

A directory's execute permission allows a user to traverse it. Removing execute permission can make files inside inaccessible even if the files themselves are readable.

## Security note

Avoid using `chmod -R 777` as a troubleshooting shortcut. It grants broad access and usually hides the actual ownership or permission problem. Identify the required user, group, and minimum access instead.
