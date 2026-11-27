# Privacy Policy — SeatGuard

**Effective Date**: November 27, 2026  
**Vendor**: SDAI Labs  
**Product**: SeatGuard — Inactive User & License Optimizer for Jira (Atlassian Forge Cloud App)

## 1. Zero External Data Egress ("Runs on Atlassian")

SeatGuard is built **100% natively on Atlassian Forge**. All application compute and data storage execute exclusively within Atlassian's cloud infrastructure.

- **No external servers**: SDAI Labs does not operate any external backend, database, analytics collector, or third-party API endpoint for SeatGuard.
- **Zero outbound network requests**: The app manifest contains zero `permissions.external`, `remotes`, or external `fetch` egress permissions.
- **No third-party data sharing**: Because customer data never leaves Atlassian's infrastructure, SDAI Labs never collects, transmits, sells, or shares customer data with third parties.

## 2. Zero Personal Data Stored at Rest (Opaque `accountId` Only)

SeatGuard uses Atlassian Forge Key-Value Storage (`@forge/kvs`), which is strictly isolated per Atlassian tenant and governed by Atlassian's cloud security and data residency controls.

**SeatGuard never copies, caches, or persists personal data (`displayName`, `emailAddress`, or profile attributes) in Forge KVS.** All stored records reference users strictly by Atlassian's opaque `accountId`, and human-readable names/emails are resolved live on demand from Jira (`GET /rest/api/3/user/bulk`) only while an authorized Jira Admin views the dashboard or exports a CSV.

| Data Category | Stored Fields (Zero PII) | Purpose & Retention |
| :--- | :--- | :--- |
| Latest Scan Snapshot | Opaque `accountId`, product group names, product tier, activity status, estimated seat cost | Identify inactive licensed seats; scan chunks auto-expire in 14 days |
| VIP Allowlist | Opaque `accountId`, protected group names | Shield designated executives/VIPs from automated or manual seat revocation until removed by a Jira Admin |
| Grace Period Queue & 30-Day Undo Records | Opaque `accountId`, group name, timestamps, undo token | Allow 1-click restoration of recently revoked seats; undo records expire automatically after 30 days |
| Audit Log | Action, timestamp, actor `accountId`, target `accountId`, group name, outcome | Provide downloadable SOC2 / ISO27001 compliance records and realized ROI ledger (retained up to 365 days) |
| Policy Configuration | Inactivity threshold, grace days, dry-run flag, schedule, seat prices | Execute admin-configured scan and revocation policies |

## 3. Permissions (Least-Privilege Scopes)

- `read:jira-user`: Discover product-access groups, licensed users, and resolve live display names on dashboard view.
- `read:jira-work`: Check recent Jira issue activity (`updatedBy` and issue comments).
- `manage:jira-configuration`: Remove or restore non-admin product-access group membership only upon explicit admin action or an admin-enabled schedule.
- `storage:app`: Store tenant-isolated configuration, VIP allowlist, grace queue, 30-day undo records, and `accountId`-only audit logs within Atlassian Forge KVS.

## 4. Data Deletion & Uninstall

Uninstalling SeatGuard from your Atlassian Cloud site stops all scheduled triggers immediately. Tenant Forge storage lifecycle and deletion follow Atlassian Forge's standard app uninstallation and data-retention policies. Because no personal data is cached outside Jira, user deletion or anonymization in Jira is reflected immediately on the next dashboard load.

## 5. Contact & Privacy Requests

For privacy inquiries, data-handling questions, or support requests, please submit an issue via our official support tracker:  
https://github.com/sdailabs/seatguard/issues
