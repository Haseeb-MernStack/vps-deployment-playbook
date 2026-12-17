# Intrusion Detection and Security Monitoring

## Purpose

Understand the difference between preventive controls and monitoring that helps identify suspicious activity.

No single tool can guarantee that a VPS is uncompromised. Monitoring is useful only when alerts are reviewed and incidents have a response process.

## Layers of defense

- **Authentication:** SSH keys, strong identity controls, and limited administrative access.
- **Network controls:** Provider firewall, UFW, private networking, and restricted service exposure.
- **Patch management:** OS, runtime, application, and dependency updates.
- **Host monitoring:** Authentication events, service changes, resource anomalies, and file integrity where appropriate.
- **Application monitoring:** Authentication failures, authorization events, unexpected errors, and abuse patterns.
- **Centralized logging:** Protected logs stored outside the server where appropriate.
- **Incident response:** A documented process for containment, investigation, recovery, and communication.

## Inspect authentication logs

On Ubuntu systems using systemd journal:

```bash
sudo journalctl -u ssh --since "24 hours ago"
```

Depending on the system configuration, authentication events may also appear in:

```bash
sudo journalctl _COMM=sshd --since "24 hours ago"
```

Do not assume all distributions or provider images use identical log sources.

## Inspect failed services and recent warnings

```bash
systemctl --failed
sudo journalctl -p warning --since "24 hours ago"
```

## Tools to research

Evaluate tools based on your threat model, maintenance capacity, and compatibility:

- Fail2ban for configured repeated-failure patterns.
- Auditd for selected system audit events.
- A file-integrity monitoring tool for critical files.
- A centralized log platform for multi-server environments.
- Endpoint detection and response products where appropriate.
- Cloud/provider security monitoring features.

Do not install several overlapping agents without understanding their resource use, data collection, permissions, and alert quality.

## Basic incident response sequence

1. **Validate:** Confirm the alert is real and identify affected systems.
2. **Contain:** Restrict suspicious access without destroying evidence.
3. **Preserve:** Retain relevant logs and timestamps.
4. **Investigate:** Determine the likely entry point and scope.
5. **Eradicate:** Remove unauthorized access and fix the underlying weakness.
6. **Recover:** Restore from known-good sources and rotate affected credentials.
7. **Review:** Document lessons and improve controls.

If compromise is suspected, do not rely on the potentially compromised VPS as the only source of evidence or recovery. Use trusted systems and provider support as appropriate.

## Privacy

Logs may contain IP addresses, usernames, URLs, and other sensitive data. Restrict access, define retention, and redact before sharing diagnostic output publicly.
