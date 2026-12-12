# New job postings from Greenhouse, Lever and Ashby to Slack (n8n template)

![Workflow canvas](canvas.png)

## What it does

Every hour, posts **one Slack message** listing the job postings that appeared since the last run on the career pages you follow (Greenhouse, Lever, Ashby and other ATS public job boards), filtered by keyword, location or remote. No message when nothing is new.

Nodes: Schedule, Settings, Run Apify Actor, Format Slack message, Post to Slack.

Trigger: **Schedule**, every hour.

The data comes from the Apify Actor [ATS Job Postings Feed](https://apify.com/brainsower/ats-jobs-feed?fpr=2vk49s), called through the Apify API (`run-sync-get-dataset-items`) with a plain HTTP Request node, so no community node is needed.

## Requirements

- n8n (cloud or self-hosted, tested on n8n 3.5.6).
- An Apify account and its API token (Apify Console > Settings > API & Integrations). The [ATS Job Postings Feed](https://apify.com/brainsower/ats-jobs-feed?fpr=2vk49s) Actor runs on your account.
- A credential for the destination: Slack (`Post to Slack`, channel from Settings).

## Setup

1. In n8n, **Import from File** > `workflow.n8n.json`.
2. Open **Run Apify Actor** > Credential > *Header Auth*: name `Authorization`, value `Bearer YOUR_APIFY_TOKEN`.
3. Open the destination node and select your credential (Slack (`Post to Slack`, channel from Settings)).
4. Edit **Settings** (below), run once with **Execute workflow**, then activate.

## Settings

All parameters are in the **Settings** node at the start of the workflow:

| Field | Meaning |
|---|---|
| `companies` | Comma-separated `ats:board` list, e.g. `greenhouse:stripe, lever:palantir, ashby:ramp`. |
| `keywords` | Keep jobs whose title matches one of these words (empty = all). |
| `locations` | Keep jobs in these locations (empty = all). |
| `remoteOnly` | `true` to keep remote jobs only. |
| `slackChannel` | Channel name, e.g. `#jobs`. |

## Cost per run

The Actor uses pay-per-event pricing on Apify: $0.001 per job returned. You pay only these events, no Apify compute.

Example: 5 boards with 3 new matching jobs per hour = **$0.003 per run**; a run with no new job costs nothing in events.

Measured test run (2026-12-12): 3 jobs = $0.003 in events, 3.3 s.

Set **Maximum cost per run** on the Actor in Apify if you want a hard cap.

## Links

- Actor: https://apify.com/brainsower/ats-jobs-feed?fpr=2vk49s
- Tutorial: https://tools.brainsower.com/tutorials/ats-jobs-feed/
