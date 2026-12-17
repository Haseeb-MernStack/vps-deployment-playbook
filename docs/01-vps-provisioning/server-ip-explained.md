# Understanding Your Server IP Address

## Purpose

Understand the public and private addresses associated with a VPS.

## Public IP

A public IP address is reachable through the internet, subject to routing, provider controls, and your server firewall. Your domain's DNS records may point to this address.

## Private IP

A private address is used within a private network and is not globally routed on the public internet. Providers may assign private networking addresses for communication between instances.

## Inspect addresses

**Run on:** VPS

```bash
ip address
ip route
```

`ip address` lists network interfaces and assigned addresses. `ip route` shows routing information.

Do not assume the first listed address is the public address. Provider networking may use NAT or other arrangements. Confirm the public IP in the provider dashboard.

## Security note

An IP address is not a password, but publishing it can reveal infrastructure details. Do not publish private server addresses, internal network maps, or access information without a reason.
