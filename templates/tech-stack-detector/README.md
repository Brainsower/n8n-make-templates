# Enrich company websites in Google Sheets with their tech stack (n8n template)

![Workflow canvas](canvas.png)

## What it does

Reads the websites listed in a Google Sheet, detects the technologies of each site and writes them back on the same row: all technologies, plus CMS, ecommerce and analytics columns. Qualify a lead list, segment prospects or see what competitors run.

Nodes, in order: Execute workflow, Settings, Read sheet, Collect domains, Run Apify Actor, Map columns, Update rows.

Trigger: **Manual** (`Execute workflow`). Replace it with a Schedule node to refresh the list regularly.

The data comes from the Apify Actor [Website Tech Stack Detector](https://apify.com/brainsower/tech-stack-detector?fpr=2vk49s), called through the Apify API (`run-sync-get-dataset-items`) with a plain HTTP Request node, so no community node is needed.

## Requirements

- n8n (cloud or self-hosted, tested on n8n 3.5.6).
- An Apify account and its API token (Apify Console, Settings, API & Integrations). The [Website Tech Stack Detector](https://apify.com/brainsower/tech-stack-detector?fpr=2vk49s) Actor runs on your account.
- A credential for the destination: Google Sheets (`Read sheet` and `Update rows`).

## Setup

1. In n8n, **Import from File** and pick `workflow.n8n.json`.
2. On every HTTP Request node, choose Credential *Header Auth*: name `Authorization`, value `Bearer YOUR_APIFY_TOKEN`.
3. Select your credential on the destination node (Google Sheets (`Read sheet` and `Update rows`)).
4. Edit **Settings** (below), run once with **Execute workflow**, then activate.

## Settings

All parameters are in the **Settings** node at the start of the workflow:

| Field | Meaning |
|---|---|
| `spreadsheetId` | The ID in your sheet URL. |
| `sheetName` | Tab name. Columns: your domain column, plus `technologies, cms, ecommerce, analytics, techCheckedAt`. |
| `domainColumn` | Name of the column that holds the website (domain or URL). |
| `onlyEmptyRows` | `true` to skip rows that already have technologies. |
| `maxSites` | Maximum sites per run (cost control). |

## Cost per run

The Actor uses pay-per-event pricing on Apify: $0.0015 per site analyzed. You pay only these events, no Apify compute.

Example: 1,000 websites = 1,000 x 0.0015 = **$1.50**.

Measured test run (2026-12-12): 3 site-analyzed = $0.0045 in events at list prices, 3.6 s on Apify.

Set **Maximum cost per run** on the Actor in Apify if you want a hard cap.

## Links

- Actor: https://apify.com/brainsower/tech-stack-detector?fpr=2vk49s
- Tutorial: https://tools.brainsower.com/tutorials/tech-stack-detector/
