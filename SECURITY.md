# Security Overview — SeatGuard

**Vendor**: SDAI Labs  
**Architecture**: 100% Atlassian Forge (`Runs on Atlassian` Eligible)

## Zero External Egress Guarantee

- SeatGuard executes exclusively inside Atlassian's Forge runtime.
- `manifest.yml` declares **zero** external domains (`permissions.external` is absent), **zero** external `remotes`, and **zero** outbound `fetch` endpoints.
- No Atlassian Organization API keys, personal access tokens, or external credentials are required or stored.

## Built-In Operational Guardrails

- **Dry-Run by Default**: Newly installed instances never revoke seats until a Jira Administrator explicitly disables Dry-Run Mode.
- **Automatic Admin & Self-Lockout Protection**: Site/Jira Administrators and the acting administrator are automatically shielded from revocation.
- **Fail-Closed Scanning**: If an API pagination or scan call is incomplete, automated revocations are blocked.
- **30-Day Reversible Recovery**: Every revocation writes a 30-day restore record and an immutable SOC2/ISO27001 audit log entry inside tenant-isolated Forge KVS.

## Reporting a Vulnerability

If you discover a security issue, please report it privately via [GitHub Security Advisories](https://github.com/sdailabs/seatguard/security/advisories/new) or open a ticket at https://github.com/sdailabs/seatguard/issues without including sensitive tenant data.
