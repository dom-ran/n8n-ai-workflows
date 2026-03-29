# n8n AI Workflow Templates

Production-ready n8n workflow templates that automate real business processes using AI. Each workflow is a complete, importable JSON file with documentation — ready to deploy in minutes.

## Workflows

### 01 — [AI Invoice Processor](workflows/01-ai-invoice-processor/)
Extracts structured data from PDF invoices received via email. Claude reads the PDF, pulls out vendor, line items, totals, and dates, then logs everything to Google Sheets and notifies via Slack.

```
Gmail → Extract PDF → Claude API → Google Sheets → Slack
```

### 02 — [Lead Enrichment Pipeline](workflows/02-lead-enrichment-pipeline/)
Enriches new leads automatically. When a company name is added to a spreadsheet, the workflow scrapes their website, uses Claude to build a company profile, scores against your ICP, and alerts on high-value prospects.

```
Google Sheets Trigger → Fetch Website → Claude API → Score & Enrich → Slack Alert
```

### 03 — [AI Web Scraper](workflows/03-ai-web-scraper/)
Scheduled daily scraper that fetches pages from a configurable URL list, uses Claude to extract structured data (products, jobs, articles, etc.), stores results in Airtable, and posts a summary report.

```
Schedule → Read URLs → Fetch Pages → Claude API → Airtable → Slack Report
```

### 04 — [AI Email Classifier](workflows/04-ai-email-classifier/)
Classifies incoming emails by category and priority, then routes them automatically: urgent emails get Slack alerts, support requests get auto-drafted replies, spam is archived, and everything is logged.

```
Gmail → Claude API → Switch (urgent/support/spam/inquiry) → Route to Action
```

### 05 — [AI Slack Assistant](workflows/05-ai-slack-assistant/)
A Slack bot that answers questions using Claude. Mention the bot in a channel, it responds in a thread, and logs all Q&A pairs to Google Sheets for review.

```
Slack Trigger → Claude API → Thread Reply → Google Sheets Log
```

### 06 — [GHL AI Lead Router](workflows/06-ghl-ai-lead-router/)
Classifies, scores, and routes new GoHighLevel contacts using Claude. Hot leads get instant personalized SMS + Slack alerts. Warm leads enter an email nurture sequence. Cold leads and spam are logged for review. Writes AI-generated tags and scores back to GHL custom fields.

```
GHL Webhook → Normalize → Claude API → Update GHL Tags → Route by Urgency
                                                            ├── HOT  → SMS + Slack Alert
                                                            ├── WARM → Email Nurture
                                                            └── COLD → Log
```

## Quick Start

### Prerequisites
- An n8n instance ([cloud](https://n8n.io) or [self-hosted](docs/setup-guide.md))
- An [Anthropic API key](https://console.anthropic.com) for Claude
- Google account (for Gmail + Sheets)
- Slack workspace (for notifications)

### Import a Workflow
1. Download or clone this repo
2. Open your n8n instance
3. Go to **Workflows > Import from File**
4. Select any `workflow.json` file
5. Configure credentials (see each workflow's README)
6. Activate the workflow

See the [Setup Guide](docs/setup-guide.md) for detailed credential and service configuration.

## Tools Used

| Tool | Used In | Purpose |
|------|---------|---------|
| **Claude API** (Anthropic) | All workflows | AI analysis, extraction, classification, generation |
| **Gmail** | 01, 04 | Email trigger, attachments, auto-responses |
| **Google Sheets** | 01, 02, 03, 04, 05 | Data storage, triggers, logging |
| **Slack** | 01, 02, 03, 04, 05 | Notifications, alerts, bot interface |
| **Airtable** | 03 | Structured data storage for scraped content |
| **GoHighLevel API** | 06 | CRM contact management, SMS/email delivery, lead routing |
| **HTTP Request** | 02, 03, 06 | Website fetching, API calls |
| **Code (JavaScript)** | All workflows | Data transformation, HTML cleaning, parsing |

## Repository Structure

```
n8n-ai-workflows/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── setup-guide.md
└── workflows/
    ├── 01-ai-invoice-processor/
    │   ├── workflow.json
    │   └── README.md
    ├── 02-lead-enrichment-pipeline/
    │   ├── workflow.json
    │   └── README.md
    ├── 03-ai-web-scraper/
    │   ├── workflow.json
    │   └── README.md
    ├── 04-ai-email-classifier/
    │   ├── workflow.json
    │   └── README.md
    ├── 05-ai-slack-assistant/
    │   ├── workflow.json
    │   └── README.md
    └── 06-ghl-ai-lead-router/
        ├── workflow.json
        └── README.md
```

## Contributing

Contributions are welcome. To add a new workflow:

1. Fork this repo
2. Create a new directory under `workflows/` following the naming pattern
3. Include a valid `workflow.json` (exportable from n8n) and a `README.md`
4. Update this main README with the new workflow
5. Submit a pull request

## License

[MIT](LICENSE)
