# Creating a VPS

## Purpose

Create a new VPS through your hosting provider's control panel. The exact dashboard labels differ between providers, so this guide describes the decisions rather than inventing provider-specific button names.

## Prerequisites

- A provider account with permission to create servers.
- A payment method or account balance if required.
- A selected region and server plan.
- An SSH public key, if the provider supports adding one during creation.
- A secure place to store recovery information.

## Step 1 — Choose a server plan

**Run on:** Provider dashboard

Select a plan based on your application's measured or estimated CPU, RAM, storage, and network needs. For a learning server, use a low-cost plan that is sufficient for the exercises, but do not assume it is suitable for production traffic.

Check whether the plan includes backups, snapshots, IPv4, IPv6, and a recovery console.

## Step 2 — Select the region

**Run on:** Provider dashboard

Choose a region based on your users, data residency requirements, available services, and latency. A region geographically close to you is not necessarily best if your application's users are elsewhere.

## Step 3 — Select the operating system

**Run on:** Provider dashboard

For this playbook, select **Ubuntu Server 24.04 LTS**, preferably the provider's official image. Confirm the image name and version before creating the server.

Do not select an image with unknown preinstalled software unless you understand and trust its source.

## Step 4 — Configure access

**Run on:** Provider dashboard

If the provider offers SSH public-key installation, add your public key. The public key is safe to install on the server; never upload or share your private key.

If you have not created a key pair yet, follow [SSH key authentication](ssh-key-authentication.md). Some providers allow key injection only at creation time; others let you add keys later.

## Step 5 — Review and create

**Run on:** Provider dashboard

Before confirming, review:

- Server name/hostname.
- Region.
- Operating-system image.
- CPU, RAM, and storage.
- Public IP availability.
- SSH key selection.
- Backup and snapshot options.
- Price, renewal, and billing terms.

Create the VPS and wait for the provider to report that it is ready.

## Step 6 — Record non-secret connection details

Record these in a private password manager or secure operations document:

- Public IP address.
- Server hostname.
- Operating-system image and version.
- Initial SSH username supplied by the provider.
- SSH port, if non-standard.
- Provider recovery-console location.

Never commit this information to a public repository if it identifies private infrastructure. Never record passwords or private keys in this document.

## Step 7 — Confirm recovery access

**Run on:** Provider dashboard

Locate the web console, rescue mode, or recovery procedure. You may need it if firewall or SSH configuration prevents remote access.

Do not proceed with SSH hardening until you know how to regain access through the provider.

## Verification checklist

- [ ] Provider reports the VPS is running.
- [ ] The selected OS image is correct.
- [ ] You can see the assigned IP address.
- [ ] You know the initial SSH username and port.
- [ ] You know how to access the recovery console.
- [ ] You have not exposed private keys or credentials.

## Troubleshooting

If the server does not start, check provider status and the control-panel event log. If no public IP is assigned, review the plan and network configuration. If the selected image differs from the guide, stop and adapt the instructions rather than blindly running commands.

## Next

Read [Choosing an operating system](choosing-an-os.md), then [SSH access](ssh-access.md).
