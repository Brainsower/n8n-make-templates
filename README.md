# n8n templates for Brainsower Actors

Six n8n workflows you import in a minute. Each one calls an Actor of [Brainsower Tools](https://tools.brainsower.com/templates/) on your own Apify account through a plain HTTP Request node, so there is no community node to install and it also works on n8n Cloud. Each workflow was run end to end on n8n 3.5.6; the real output of that run is saved in `test-output.json` next to it.

| Template | What it does | Actor price (pay per result) | Run it |
|---|---|---|---|
| [PDF to Markdown for your AI assistant or RAG knowledge base](templates/pdf-to-text-markdown/) | Send a PDF URL to a webhook and get back one clean Markdown document: pages in order, headings and tables kept, OCR for scanned pages. | $0.003 per PDF + $0.0005 per text page ($0.004 per OCR page) | [Actor](https://apify.com/brainsower/pdf-to-text-markdown?fpr=2vk49s) |
| [New job postings from Greenhouse, Lever and Ashby to Slack](templates/ats-jobs-feed/) | Every hour, posts one Slack message listing the job postings that appeared since the last run on the career pages you follow (Greenhouse, Lever, Ashby and other ATS public job boards), filtered by keyword, location or remote. | $0.001 per job returned | [Actor](https://apify.com/brainsower/ats-jobs-feed?fpr=2vk49s) |
| [New RSS items filtered by keyword to Google Sheets](templates/rss-atom-monitor/) | Every hour, appends only the new items of your RSS or Atom feeds that match your keywords to a Google Sheet (published date, feed, title, link, summary). | $0.001 per new item + $0.001 per feed checked | [Actor](https://apify.com/brainsower/rss-atom-monitor?fpr=2vk49s) |
| [Hacker News keyword and domain alerts to Slack](templates/hacker-news-watch/) | Every 30 minutes, posts one Slack message with the new Hacker News stories that mention your keywords or link to your domains, above a points threshold. | $0.001 per new story + $0.0005 per source checked (each keyword or domain) | [Actor](https://apify.com/brainsower/hacker-news-watch?fpr=2vk49s) |
| [Weekly broken links report by email](templates/broken-links-checker/) | Every Monday at 7:00, crawls your site (robots.txt respected), checks every link and e-mails an HTML table of the broken ones with the pages where they appear. | $0.001 per page crawled + $0.0005 per link checked | [Actor](https://apify.com/brainsower/broken-links-checker?fpr=2vk49s) |
| [New pages on a competitor website to Slack](templates/competitor-new-pages-alert/) | Every morning, reads your competitors' sitemaps and posts one Slack message with the pages published since the last run (blog posts, pricing, integrations, docs…). | $0.001 per new page alert + $0.002 per domain checked | [Actor](https://apify.com/brainsower/competitor-new-pages-alert?fpr=2vk49s) |

## Use a template

1. Open the folder of a template, download `workflow.n8n.json`.
2. In n8n, choose **Import from File**.
3. Add your Apify token as a *Header Auth* credential (`Authorization`: `Bearer YOUR_APIFY_TOKEN`) and your destination credential (Slack, Google Sheets or SMTP).
4. Edit the **Settings** node, run once, then activate.

The files contain no credential and no token. The Apify links are affiliate links; the price you pay does not change. No result or income is promised.

Pages with screenshots, settings and cost examples: [tools.brainsower.com/templates/](https://tools.brainsower.com/templates/).

A Make version is not published yet.

## License

MIT, see [LICENSE](LICENSE).
