# Shared Hosting vs VPS

## Purpose

Compare common hosting models so you can choose infrastructure based on the application and the operational work you are prepared to own.

| Area | Shared hosting | Unmanaged VPS |
|---|---|---|
| Server administration | Mostly handled by provider | Mostly your responsibility |
| Root-level access | Usually unavailable | Usually available |
| Custom services | Often restricted | Broad control, subject to provider policy |
| Resource allocation | Shared plan limits | Allocated virtual resources |
| Maintenance | Provider manages much of the platform | You manage OS and installed services |
| Learning Linux/server operations | Limited | Excellent hands-on environment |
| Operational responsibility | Lower | Higher |
| Typical use | Traditional websites and supported CMS apps | Custom APIs, workers, containers, full-stack apps |

## Choose shared hosting when

- Your site fits the provider's supported runtime and features.
- You want the provider to handle most server administration.
- You do not need custom daemons, containers, or system-level configuration.
- Your priority is simplicity rather than infrastructure control.

## Choose a VPS when

- You need custom runtime versions or background workers.
- You need Docker, custom reverse-proxy rules, or system services.
- You want to manage the server and understand its internals.
- You can maintain security, backups, monitoring, and updates.

## Questions to answer before purchasing

1. What application and services will run?
2. What are the application's CPU, RAM, storage, and network needs?
3. Does the provider support your required OS and region?
4. Are backups and snapshots included or extra?
5. Can you access a recovery console if SSH stops working?
6. What support and network policies apply?

## Key takeaway

Choose the least complex hosting model that meets your application's needs. A VPS provides control, but that control comes with ongoing responsibility.
