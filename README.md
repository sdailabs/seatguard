# SeatGuard — Inactive User & License Optimizer for Jira

**Published by SDAI Labs** · **100% Runs on Atlassian (Zero External Data Egress)**

SeatGuard helps Jira Cloud administrators automatically detect and safely reclaim inactive Jira, Jira Service Management (JSM), and Confluence seats — without sending a single byte of employee data outside Atlassian's cloud.

## Key Capabilities

- **Multi-Product Executive License Ledger**: Auto-discovers licensed Jira, JSM, and Confluence product-access groups (`applicationrole`), checks real Jira issue activity (`updatedBy` + comments/updates), and displays Idle License Spend alongside your 365-day audit-verified Reclaimed ROI.
- **Safety-First Revocation**: Starts in **Dry-Run Safe Mode** by default, with a configurable **Grace Period** review queue, **VIP Allowlist**, automatic **Jira Admin protection**, self-lockout guard, and fail-closed incomplete-scan blocking.
- **30-Day 1-Click Undo**: Every revoked seat is stored with a 30-day native TTL so admins can restore any user in one click.
- **Okta / Entra SCIM Auto-Detect + CSV Export**: Detects IdP/SCIM-managed read-only groups automatically and generates a ready-to-import deprovisioning CSV.
- **SOC2 / ISO27001 Audit Log**: Every dry-run, revocation, SCIM block, and seat restore is recorded in an immutable, downloadable CSV audit log.

> **Transparency Note**: SeatGuard evaluates real Jira issue updates and comments via Atlassian's built-in Jira REST APIs. View-only users leave no JQL trace without external Organization API egress.

## Documentation & Policies

- [Privacy Policy](./PRIVACY.md)
- [Terms of Use & EULA](./TERMS.md)
- [Security & Runs on Atlassian Architecture](./SECURITY.md)

## Support

Need help, have a feature request, or want to report a bug?
Open a ticket on our [Public Support & Issue Tracker](https://github.com/sdailabs/seatguard/issues).
