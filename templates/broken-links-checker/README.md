# Weekly broken links report by email (n8n template)

![Workflow canvas](canvas.png)

## What it does

Every Monday at 7:00, crawls your site (robots.txt respected), checks every link and e-mails an HTML table of the broken ones with the pages where they appear. No e-mail when nothing is broken.

Nodes: Schedule, Settings, Run Apify Actor, Build HTML report, Send report.

Trigger: **Schedule**, weekly (Monday 7:00).

The data comes from the Apify Actor [Broken Links Checker](https://apify.com/brainsower/broken-links-checker?fpr=2vk49s), called through the Apify API (`run-sync-get-dataset-items`) with a plain HTTP Request node, so no community node is needed.

## Requirements

- n8n (cloud or self-hosted, tested on n8n 3.5.6).
- An Apify account and its API token (Apify Console > Settings > API & Integrations). The [Broken Links Checker](https://apify.com/brainsower/broken-links-checker?fpr=2vk49s) Actor runs on your account.
- A credential for the destination: E-mail (`Send report`, SMTP).

## Setup

1. In n8n, **Import from File** > `workflow.n8n.json`.
2. Open **Run Apify Actor** > Credential > *Header Auth*: name `Authorization`, value `Bearer YOUR_APIFY_TOKEN`.
3. Open the destination node and select your credential (E-mail (`Send report`, SMTP)).
4. Edit **Settings** (below), run once with **Execute workflow**, then activate.

## Settings

All parameters are in the **Settings** node at the start of the workflow:

| Field | Meaning |
|---|---|
| `siteUrl` | Start page of the crawl. |
| `maxPages` | Maximum pages crawled (cost control). |
| `alsoCheckUrls` | Optional comma-separated URLs to check every week (e.g. key landing pages). Empty = none. |
| `checkExternalLinks` | `true` to also check links to other websites. |
| `emailTo` | Recipient. |
| `emailFrom` | Sender allowed by your SMTP server. |

## Cost per run

The Actor uses pay-per-event pricing on Apify: $0.001 per page crawled + $0.0005 per link checked. You pay only these events, no Apify compute.

Example: a 50-page site with 300 unique links = 0.05 + 0.15 = **$0.20 per weekly run** (≈ $0.87 a month).

Measured test run (2026-12-12): 5 pages + 10 links = $0.010 in events, 21.8 s.

Set **Maximum cost per run** on the Actor in Apify if you want a hard cap.

## Links

- Actor: https://apify.com/brainsower/broken-links-checker?fpr=2vk49s
- Tutorial: https://tools.brainsower.com/tutorials/broken-links-checker/
