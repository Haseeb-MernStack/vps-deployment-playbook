# What Is a Virtual Private Server (VPS)?

## Purpose

Understand what a VPS is, what it provides, and when it may be a suitable place to host an application.

## Definition

A Virtual Private Server (VPS) is a virtual machine running on a physical host. A virtualization platform allocates resources such as CPU time, memory, storage, and network connectivity to the virtual machine. You receive administrative access to an operating system running inside that virtual machine.

A VPS behaves much like a separate server: you can install software, create users, configure a firewall, run application processes, and manage services. The physical hardware is still shared with other virtual machines on the host, according to the provider's infrastructure and isolation model.

## What can run on a VPS?

Examples include:

- A static website served by Nginx or Caddy.
- A Node.js, Python, PHP, or Java API.
- A React or Next.js application.
- A database, when you can properly secure and maintain it.
- Background workers, scheduled jobs, and queues.
- Docker containers and supporting services.

## What does a VPS usually include?

The exact offering differs by provider, but commonly includes:

- vCPU allocation.
- RAM.
- SSD or NVMe storage.
- A public IP address, often IPv4 and sometimes IPv6.
- An operating-system image.
- Network transfer limits or policies.
- A provider control panel for power, console, snapshots, and rebuild operations.

Do not assume every plan includes backups, DDoS protection, a static IPv4 address, managed databases, or unlimited traffic. Check the plan details.

## VPS responsibilities

With an unmanaged VPS, you are generally responsible for:

- Operating-system updates.
- User and SSH access.
- Firewall configuration.
- Application and database installation.
- TLS certificates.
- Monitoring and logs.
- Backups and restore tests.
- Incident response and capacity planning.

A managed VPS may include some of these services, but the exact scope must be confirmed with the provider.

## When should you use a VPS?

A VPS may be appropriate when you need more control than shared hosting offers, need to run custom backend services, or want to learn server administration.

It is not automatically the best choice. Shared hosting, platform-as-a-service products, serverless platforms, or managed application hosting may be simpler for a small site or a team that does not want to maintain servers.

## Important distinction

A VPS is infrastructure, not a complete deployment solution. Buying one does not automatically make an application secure, backed up, monitored, or production-ready.

## Next

Continue to [Shared hosting vs VPS](shared-hosting-vs-vps.md).
