# IT Asset Lifecycle Tracker

An n8n workflow that monitors a mixed Mac/Windows device fleet for warranty expirations, MDM compliance gaps, refresh candidates, and outdated OS versions — and posts a formatted weekly report to Slack automatically.

## The Problem

Staying on top of fleet health across a distributed team means tracking four things simultaneously: warranties expiring before you can renew them, devices that have dropped off MDM and could be a security risk, hardware old enough to need replacement planning, and endpoints running outdated operating systems. Doing this manually from a spreadsheet takes time and is easy to let slide.

This workflow runs every Monday morning and posts a Slack digest so the right information is in front of you at the start of the week — without any manual effort.

## What It Monitors

- **Expired warranties** — devices whose warranty date has already passed
- **Warranties expiring within 60 days** — advance notice before renewals lapse
- **MDM check-in gaps** — devices with no MDM activity in over 30 days (potential security gap or lost/stolen device)
- **Refresh candidates** — devices provisioned more than 3 years ago
- **Outdated OS** — endpoints not running the latest macOS or Windows release

Each category is color-coded in Slack (red, yellow, green) so the report is scannable in seconds.

## Workflow Overview

```
Schedule (Monday 9AM) ──► Read Google Sheet ──► Analyze Fleet ──► Compose Message ──► Post to Slack
         │
Manual Trigger ──────────────────────────────────────────────────────────────────────────────►
```

**Nodes:**
| Node | Type | What It Does |
|---|---|---|
| Weekly Monday 9AM | Schedule Trigger | Fires automatically every Monday at 9:00 AM |
| Manual Trigger | Manual | Run on demand for testing or ad-hoc reports |
| Read Asset Inventory | Google Sheets | Reads all rows from the device inventory sheet |
| Analyze Fleet | Code (JS) | Runs all four checks and groups results by category |
| Compose Slack Message | Code (JS) | Formats the grouped findings into a Slack block message |
| Send to Slack | Slack | Posts the report to #it-asset-management |

## Files

| File | Description |
|---|---|
| `IT_Asset_Lifecycle_Tracker.json` | n8n workflow — import directly into your n8n instance |
| `IT_Asset_Inventory.csv` | 18-row mock fleet dataset for Google Sheets |
| `SETUP.md` | Step-by-step setup guide with credential configuration and troubleshooting |

## Quick Start

1. Import `IT_Asset_Lifecycle_Tracker.json` into n8n (Workflows → Import from File)
2. Create a Google Sheet from `IT_Asset_Inventory.csv` and connect the Google Sheets credential
3. Create a `#it-asset-management` Slack channel and connect the Slack credential
4. Run the Manual Trigger to test — the Slack report should appear within seconds
5. Activate the workflow to enable weekly automated runs

Full setup instructions with credential configuration and troubleshooting are in [SETUP.md](SETUP.md).

## Sample Slack Output

```
💻 IT Asset Report — Jun 16, 2026

Fleet Summary: 18 devices (17 active, 1 in storage)

🔴 Expired Warranties: 5 devices
    → MacBook Pro 14" M2 (MBP-2022-001, Sarah Mitchell) — expired 2025-03-15
    → MacBook Pro 16" M2 (MBP-2022-002, Tom Williams) — expired 2025-01-20
    → Dell Latitude 5530 (DEL-2022-003, Marcus Johnson) — expired 2025-06-01
    ...

⚠️ Warranties Expiring Within 60 Days: 1
    → MacBook Air 13" M2 (MBA-2023-004, Jessica Martinez) — expires in 14 days

⚠️ Unresponsive Devices (no MDM check-in >30 days): 3
    → MacBook Air 15" M2 (MBA-2023-006, Rachel Chen) — last seen 38 days ago
    ...

🔄 Refresh Candidates (>3 years old): 5
🟡 Outdated OS (not on latest): 4

🟢 All devices checking in to MDM  ← when no issues found in a category
───────────────────
Next report: Jun 23, 2026
```

## Built With

- [n8n](https://n8n.io) — workflow automation
- Google Sheets — device inventory data source
- Slack — reporting output
- JavaScript — fleet analysis and message formatting logic
