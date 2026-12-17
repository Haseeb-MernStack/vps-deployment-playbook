# How a VPS Works

## The basic model

A physical server in a provider's data center runs a virtualization platform. That platform creates isolated virtual machines and allocates resources to each one. Your VPS runs its own guest operating system and applications.

```text
Internet
   |
Provider network and physical host
   |
Virtualization platform
   |
Your virtual machine (VPS)
   |
Ubuntu Server
   |
Firewall / SSH / Nginx
   |
Your application and supporting services
```

This is a conceptual diagram. Providers use different virtualization, networking, storage, and isolation technologies.

## Important resources

### CPU

CPU capacity affects how much work can be performed at a time. Providers may describe it as vCPUs. A vCPU is a virtual allocation and does not always map directly to a dedicated physical core.

### RAM

RAM is working memory used by the operating system and processes. If memory is exhausted, services may fail or the Linux out-of-memory mechanism may terminate processes.

### Storage

Storage holds the operating system, application files, databases, logs, and backups. Check capacity, performance characteristics, and whether snapshots count toward storage or billing.

### Network

The VPS communicates through virtual network interfaces. A public IP allows internet traffic to reach the server, subject to provider networking and your firewall rules.

### Operating system

The guest OS manages processes, users, files, packages, networking, and services. This playbook initially uses Ubuntu Server 24.04 LTS.

## Request flow example

A browser requests `https://example.com`. DNS resolves the domain to an IP address. The request reaches the server on HTTPS port 443. A web server such as Nginx terminates TLS and may forward the request to an application listening on a private local port.

The exact architecture depends on the application and deployment design.

## Next

Read [Choosing a VPS provider](choosing-a-vps-provider.md) and [Choosing server resources](choosing-server-resources.md).
