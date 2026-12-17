# Processes and Services

## Purpose

Learn how to inspect running processes and network listeners on Ubuntu.

## Processes

A process is a running instance of a program.

```bash
ps aux
top
```

If installed, `htop` provides an interactive process viewer:

```bash
htop
```

Press `q` to exit.

## Find a process

```bash
pgrep -a nginx
```

This prints matching process IDs and command lines when a matching process exists.

## Stop a process

Prefer the service manager or application's documented shutdown method. Sending a signal directly can interrupt work.

For a process you own and have identified:

```bash
kill PID
```

Replace `PID` with the exact process ID. Do not use broad `killall` commands without understanding which processes will match.

## Inspect listening ports

```bash
sudo ss -tulpn
```

This lists listening TCP and UDP sockets and, with elevated privileges, associated process information.

## Services

On Ubuntu, system services are commonly managed by systemd.

```bash
systemctl status ssh
systemctl status nginx
```

A service may be absent if its package has not been installed.

## Important distinction

A process is a running program. A service is typically a process or group of processes managed as a system service. Not every process is a systemd service.
