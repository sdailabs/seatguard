# Terms of Use & End User License Agreement (EULA) — SeatGuard

**Effective Date**: November 27, 2026  
**Vendor**: SDAI Labs  
**Product**: SeatGuard — Inactive User & License Optimizer for Jira

## 1. Agreement & Atlassian Marketplace Terms

By installing or using SeatGuard ("the App"), you agree to these Terms of Use in addition to the [Atlassian Marketplace Terms of Use](https://www.atlassian.com/licensing/marketplace/termsofuse). Where there is any conflict regarding billing, subscriptions, refunds, or Marketplace licensing, the Atlassian Marketplace Terms of Use govern.

## 2. License Grant & Pricing

SDAI Labs grants you a non-exclusive, non-transferable license to use the App on your licensed Atlassian Cloud instance(s) in accordance with your active Atlassian Marketplace subscription tier (including the Free tier for sites with up to 10 licensed users).

## 3. Administrator Responsibility & Safety Controls

SeatGuard is designed as a safety-first license governance tool (Dry-Run Mode by default, automatic Jira Admin protection, VIP Allowlist, Grace Period queue, and 30-day 1-click Undo). However:

- **Activity measurement scope**: SeatGuard evaluates Jira issue updates and comments via Atlassian's built-in Jira REST APIs. View-only activity in Jira or Confluence is not exposed via JQL without external Organization API egress.
- **Administrator review**: Your Jira Administrators remain solely responsible for reviewing inactivity thresholds, maintaining the VIP Allowlist, disabling Dry-Run Mode, and approving any manual or scheduled license revocations.

## 4. Architecture & Availability

SeatGuard runs 100% natively on Atlassian Forge. Availability, uptime, and underlying platform performance depend on Atlassian Cloud and Atlassian Forge infrastructure.

## 5. Disclaimer of Warranties & Limitation of Liability

The App is provided "AS IS" and "AS AVAILABLE" without warranties of any kind, express or implied. To the maximum extent permitted by applicable law, SDAI Labs shall not be liable for any indirect, incidental, special, consequential, or punitive damages, or any loss of profits, data, or business interruption arising out of or related to your use of the App. Total aggregate liability shall not exceed the fees paid by you for the App during the twelve (12) months preceding the claim.

## 6. Support & Contact

Technical support and licensing inquiries are handled through our official support tracker:  
https://github.com/sdailabs/seatguard/issues
