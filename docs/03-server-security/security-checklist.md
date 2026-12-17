# VPS Security Checklist

Use this checklist as a review aid, not as a certification or guarantee that a server is secure.

## Identity and access

- [ ] Each administrator has an individual account.
- [ ] Routine administration uses a non-root account.
- [ ] Sudo privileges are limited to people who need them.
- [ ] SSH public-key login has been tested.
- [ ] Private keys are stored securely and protected with passphrases.
- [ ] Unused accounts and keys are reviewed and removed through a controlled process.
- [ ] Provider console and recovery access are documented and protected.

## SSH

- [ ] Actual SSH port is documented.
- [ ] Effective SSH configuration has been inspected.
- [ ] `sshd -t` passes after configuration changes.
- [ ] Root SSH login policy is intentional.
- [ ] Password authentication policy is intentional and tested.
- [ ] A second connection was tested before closing the original session.
- [ ] SSH logs are reviewed.

## Network and firewall

- [ ] Provider firewall rules are reviewed.
- [ ] UFW policy is documented.
- [ ] SSH is allowed on the actual port.
- [ ] Only required public application ports are open.
- [ ] Databases and internal services are not unnecessarily public.
- [ ] IPv4 and IPv6 exposure have both been considered.
- [ ] Firewall changes have a recovery path.

## Updates and software

- [ ] OS release is supported.
- [ ] Security update process is defined.
- [ ] Automatic update policy is understood.
- [ ] Reboot policy is documented.
- [ ] Third-party repositories are minimized and trusted.
- [ ] Application dependencies and container images are maintained.

## Secrets and data

- [ ] No real secrets are committed to source control.
- [ ] Production and development credentials are separate.
- [ ] Secrets are readable only by required identities.
- [ ] Credential rotation procedure exists.
- [ ] Backups are stored off-server or in an independent failure domain.
- [ ] Restore procedures are tested.
- [ ] Data retention and privacy requirements are understood.

## Monitoring and response

- [ ] System and application logs are available.
- [ ] Log access and retention are controlled.
- [ ] Critical service and uptime alerts are configured.
- [ ] Disk, memory, and CPU capacity are monitored.
- [ ] Incident contacts and response steps are documented.
- [ ] Recovery from a known-good backup has been rehearsed.

## Review record

- **Server/environment:**
- **OS and version:**
- **Review date:**
- **Reviewer:**
- **Exceptions and follow-up actions:**

Do not put passwords, tokens, private keys, or sensitive infrastructure identifiers in a public copy of this checklist.
