# IT Asset Lifecycle Tracker — Setup Guide

## What This Demo Does
An n8n workflow reads a device inventory from Google Sheets, identifies devices needing attention (expired warranties, MDM gaps, refresh candidates, outdated OS), and posts a formatted weekly summary to Slack.

## Files in This Directory
- `IT_Asset_Inventory.csv` — 18 rows of mock device data for Google Sheets
- `IT_Asset_Lifecycle_Tracker.json` — n8n workflow (importable)
- `SETUP.md` — this file

---

## Step 1: Create the Google Sheet

1. Go to Google Sheets and create a new spreadsheet
2. Rename it to **IT Asset Inventory**
3. Import the CSV:
   - File > Import > Upload > select `IT_Asset_Inventory.csv`
   - Choose "Replace current sheet"
   - Separator type: Comma
4. Verify: You should see 18 data rows with 11 columns (Device ID through Status)
5. Format the date columns (H, I, J) as dates if they do not auto-detect

**Alternative:** Open the CSV directly in Google Sheets by uploading it to Google Drive, then right-click > Open with > Google Sheets.

---

## Step 2: Create the Slack Channel

1. In your Slack workspace, create a new channel: **#it-asset-management**
2. Set the channel description: "Automated weekly IT asset fleet health reports"
3. Make sure your Slack bot/app has permission to post to this channel

---

## Step 3: Import the n8n Workflow

1. Open your n8n instance
2. Go to Workflows > Import from File
3. Select `IT_Asset_Lifecycle_Tracker.json`
4. The workflow will appear with 6 nodes:
   - **Weekly Monday 9AM** (Schedule Trigger)
   - **Manual Trigger**
   - **Read Asset Inventory** (Google Sheets)
   - **Analyze Fleet** (Code)
   - **Compose Slack Message** (Code)
   - **Send to Slack** (Slack)

---

## Step 4: Connect Credentials

### Google Sheets Node
1. Click the **Read Asset Inventory** node
2. Under Credential, select your Google Sheets OAuth2 credential (or create one)
3. Set the Document to your "IT Asset Inventory" spreadsheet
4. Set the Sheet to "Sheet1" (or whatever your tab is named)
5. The operation should be "Read Rows" — it will read all rows automatically

### Slack Node
1. Click the **Send to Slack** node
2. Under Credential, select your Slack OAuth2 credential (or create one)
3. Verify the channel is set to **#it-asset-management**
4. The message field should already be set to `{{ $json.message }}`

---

## Step 5: Test the Workflow

1. Click **Manual Trigger** then click "Test Workflow" (or "Execute Workflow")
2. Watch each node execute in sequence
3. Check the **Analyze Fleet** node output — verify it found:
   - 5 expired warranties
   - 1 expiring soon (Jessica Martinez, depending on current date)
   - 3 MDM gaps (Rachel Chen, Daniel Thompson, Brian Cooper)
   - 5 refresh candidates
   - 4 outdated OS devices
4. Check the **Compose Slack Message** node output — verify the formatted message
5. Check **#it-asset-management** in Slack — the report should appear

---

## Step 6: Activate the Workflow

1. Once testing is successful, toggle the workflow to **Active**
2. The Schedule Trigger will run every Monday at 9:00 AM automatically
3. You can always click Manual Trigger for an on-demand report

---

## Step 7: Record the Demo

For the portfolio screen recording:

1. Have n8n open showing the workflow canvas
2. Have Slack open in a split screen (or separate window) showing #it-asset-management
3. Click Manual Trigger to execute the workflow
4. Show the nodes lighting up green as data flows through
5. Switch to Slack to show the formatted report appearing
6. Optionally: scroll through the Google Sheet briefly to show the source data

**Recording tips:**
- Use a clean browser window (no bookmarks bar, minimal tabs)
- Zoom to 90-100% in n8n so the full workflow fits on screen
- Keep the recording under 60 seconds
- No audio needed — the visual tells the story

---

## Expected Slack Output

The report will look like this (emoji names render as actual emoji in Slack):

```
:computer: IT Asset Report — Feb 12, 2026

Fleet Summary: 18 devices (17 active, 1 in storage)

:red_circle: Expired Warranties: 5 devices
    → MacBook Pro 14" M2 (MBP-2022-001, Sarah Mitchell) — expired 2025-03-15
    → MacBook Pro 16" M2 (MBP-2022-002, Tom Williams) — expired 2025-01-20
    → Dell Latitude 5530 (DEL-2022-003, Marcus Johnson) — expired 2025-06-01
    → Lenovo ThinkPad T14s Gen 3 (LEN-2022-014, Angela Brooks) — expired 2025-02-15
    → MacBook Air 13" M2 (MBA-2022-017, Brian Cooper) — expired 2025-04-01

:warning: Warranties Expiring Within 60 Days: 1
    → MacBook Air 13" M2 (MBA-2023-004, Jessica Martinez) — expires in X days

:warning: Unresponsive Devices (no MDM check-in >30 days): 3
    → MacBook Air 15" M2 (MBA-2023-006, Rachel Chen) — last seen 38 days ago
    → MacBook Air 13" M2 (MBA-2023-015, Daniel Thompson) — last seen 31 days ago
    → MacBook Air 13" M2 (MBA-2022-017, Brian Cooper) — last seen 54 days ago

:arrows_counterclockwise: Refresh Candidates (>3 years old): 5
    → MacBook Pro 14" M2 (MBP-2022-001, Sarah Mitchell) — provisioned 2022-03-15
    → MacBook Pro 16" M2 (MBP-2022-002, Tom Williams) — provisioned 2022-01-20
    → Dell Latitude 5530 (DEL-2022-003, Marcus Johnson) — provisioned 2022-06-01
    → Lenovo ThinkPad T14s Gen 3 (LEN-2022-014, Angela Brooks) — provisioned 2022-02-15
    → MacBook Air 13" M2 (MBA-2022-017, Brian Cooper) — provisioned 2022-04-01

:large_yellow_circle: Outdated OS (not on latest): 4
    → Dell Latitude 5530 (DEL-2022-003, Marcus Johnson) — running Windows 11 23H2
    → MacBook Air 13" M2 (MBA-2023-015, Daniel Thompson) — running macOS 15.1
    → Lenovo ThinkPad T14s Gen 3 (LEN-2022-014, Angela Brooks) — running Windows 10 22H2
    → MacBook Air 13" M2 (MBA-2022-017, Brian Cooper) — running macOS 14.5

───────────────────
Next report: Feb 19, 2026
```

---

## Troubleshooting

**Google Sheets node returns empty data:**
- Check that the credential has access to the spreadsheet
- Verify the Document ID and Sheet name are correctly selected
- Make sure the first row has headers (the node uses Row 1 as column names)

**Slack message not posting:**
- Verify the bot has been added to #it-asset-management
- Check the Slack credential has `chat:write` scope
- Try posting to a different channel to isolate the issue

**Code node errors:**
- Check that column headers in the sheet exactly match what the code expects:
  Device ID, Assigned To, Department, Device Type, Model, Serial Number, OS Version, Provisioned Date, Warranty Expiry, Last MDM Check-in, Status
- Date columns must be in YYYY-MM-DD format (or parseable by JavaScript Date)

**Day counts are off:**
- The "days ago" and "expires in X days" are calculated relative to today's date
- As time passes, the mock data will show different numbers
- To reset for a fresh demo recording, update the dates in the Google Sheet

---

## Portfolio Description

Use this text for the portfolio page:

> **IT Asset Lifecycle Tracker**
> Automated weekly fleet health reporting for a simulated 18-device mixed Mac/Windows fleet. An n8n workflow reads device inventory from Google Sheets, analyzes warranty status, MDM compliance, hardware age, and OS versions, then posts a formatted summary to Slack with color-coded severity indicators. Flags expired warranties, unresponsive devices, refresh candidates, and outdated operating systems.
