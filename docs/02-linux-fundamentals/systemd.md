# systemd Basics

## Purpose

Learn the common systemd commands used to inspect and manage Linux services.

## Check service status

```bash
systemctl status ssh
```

On Ubuntu, the SSH server service is commonly named `ssh`.

## Start and stop a service

```bash
sudo systemctl start SERVICE_NAME
sudo systemctl stop SERVICE_NAME
```

Replace `SERVICE_NAME` with the exact service. Stopping a production service interrupts it.

## Restart and reload

```bash
sudo systemctl restart SERVICE_NAME
sudo systemctl reload SERVICE_NAME
```

A restart stops and starts the service. A reload asks a service to re-read configuration without a full restart, if supported. Check the service documentation.

## Enable or disable startup

```bash
sudo systemctl enable SERVICE_NAME
sudo systemctl disable SERVICE_NAME
```

`enable` configures a service to start during the relevant boot target; it does not necessarily start it immediately. Use `--now` only when you intend to enable and start, or disable and stop, the service together.

## List failed units

```bash
systemctl --failed
```

## Read service logs

```bash
sudo journalctl -u SERVICE_NAME
sudo journalctl -u SERVICE_NAME --since "30 minutes ago"
```

## Safety

Before restarting a critical service, validate its configuration using the service's own validation command when available. Keep a recovery route for SSH and firewall changes.
