# Privacy Policy — SeatGuard

**Effective Date**: November 27, 2026  
**Vendor**: SDAI Labs  
**Product**: SeatGuard — Inactive User & License Optimizer for Jira (Atlassian Forge Cloud App)

## 1. Zero External Data Egress ("Runs on Atlassian")

SeatGuard is built **100% natively on Atlassian Forge**. All application compute and data storage execute exclusively within Atlassian's cloud infrastructure.

- **No external servers**: SDAI Labs does not operate any external backend, database, analytics collector, or third-party API endpoint for SeatGuard.
- **Zero outbound network requests**: The app manifest contains zero `permissions.external`, `remotes`, or external `fetch` egress permissions.
- **No third-party data sharing**: Because customer data never leaves Atlassian's infrastructure, SDAI Labs never collects, transmits, sells, or shares customer data with third parties.

## 2. Data Accessed & Stored Inside Your Atlassian Tenant

SeatGuard uses Atlassian Forge Key-Value Storage (`@forge/kvs`), which is strictly isolated per Atlassian tenant and governed by Atlassian's cloud security and data residency controls.

| Data Category | Purpose | Storage Location & Retention |
| :--- | :--- | :--- |
| Licensed user metadata (`accountId`, `displayName`, group membership, product tier) | Identify inactive licensed seats and compute estimated license cost | Processed in-memory during scan; latest scan summary cached inside tenant Forge KVS |
| VIP Allowlist (`accountId`, group names) | Shield designated executives/VIPs from automated or manual seat revocation | Tenant Forge KVS until removed by a Jira Admin |
| Grace Period Queue & 30-Day Undo Records | Allow 1-click restoration of recently revoked seats | Tenant Forge KVS (undo records expire automatically after 30 days) |
| Audit Log (action, timestamp, actor, `accountId`, `displayName`, outcome) | Provide downloadable SOC2 / ISO27001 compliance records and realized ROI ledger | Tenant Forge KVS (retained up to 365 days) |
| Policy Configuration (inactivity threshold, grace days, dry-run flag, schedule) | Execute admin-configured scan and revocation policies | Tenant Forge KVS |

## 3. Permissions (Least-Privilege Scopes)

- `read:jira-user`: Discover product-access groups and licensed users.
- `read:jira-work`: Check recent Jira issue activity (`updatedBy` and issue comments).
- `manage:jira-configuration`: Remove or restore non-admin product-access group membership only upon explicit admin action or an admin-enabled schedule.
- `storage:app`: Store tenant-isolated configuration, VIP allowlist, grace queue, 30-day undo records, and audit logs within Atlassian Forge KVS.

## 4. Data Deletion & Uninstall

Uninstalling SeatGuard from your Atlassian Cloud site stops all scheduled triggers immediately. Tenant Forge storage lifecycle and deletion follow Atlassian Forge's standard app uninstallation and data-retention policies. Admins may also clear or update allowlist and policy settings directly inside the app at any time.

## 5. Contact & Privacy Requests

For privacy inquiries, data-handling questions, or support requests, please submit an issue via our official support tracker:  
https://github.com/sdailabs/seatguard/issues
