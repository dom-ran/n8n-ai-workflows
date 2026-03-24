# Lead Enrichment Pipeline

Automatically enriches new leads by scraping their company website, analyzing it with Claude, scoring against your Ideal Customer Profile (ICP), and alerting your team about high-value prospects.

## What It Does

1. **Google Sheets Trigger** watches for new rows added to your Leads sheet
2. **Prepare Company URL** builds the website URL from the company name or provided URL
3. **Fetch Company Website** downloads the homepage HTML
4. **Clean HTML Content** strips scripts, styles, and tags to extract readable text
5. **Claude - Enrich Lead** analyzes the website content and returns a structured company profile
6. **Parse Enrichment Data** transforms Claude's response into spreadsheet-ready columns
7. **Update Google Sheets** writes enriched data back to the same row
8. **High Score Filter** checks if the ICP score meets your threshold (default: 7+)
9. **Slack - High Score Alert** notifies your team about promising leads

## Workflow Diagram

```
[Sheets Trigger] → [Build URL] → [Fetch Website] → [Clean HTML] → [Claude API] → [Parse] → [Update Sheets] → [ICP Filter]
                                                                                                                    ├── [Slack Alert] (score >= 7)
                                                                                                                    └── [Log] (score < 7)
```

## Tools & Services

| Service | Purpose | Tier |
|---------|---------|------|
| Google Sheets | Lead database + trigger | Free |
| Anthropic Claude API | Website analysis + ICP scoring | Pay-per-use |
| Slack | High-score lead alerts | Free |

## Setup Instructions

### 1. Import the Workflow
- Open n8n > **Workflows > Import from File** > select `workflow.json`

### 2. Configure Credentials

**Google Sheets OAuth2**
- Create OAuth credentials in Google Cloud Console
- Grant Sheets read/write access

**Anthropic API Key**
- Credentials > New > Header Auth
- Header Name: `x-api-key`, Value: your API key

**Slack OAuth2**
- Create a Slack app with `chat:write` scope

### 3. Prepare Your Spreadsheet

Create a Google Sheet with a "Leads" tab and these columns:

| Column | Required | Description |
|--------|----------|-------------|
| company_name | Yes | The company to research |
| website | No | URL (auto-generated if blank) |
| industry | Auto-filled | |
| company_size | Auto-filled | |
| employee_count_estimate | Auto-filled | |
| description | Auto-filled | |
| products_services | Auto-filled | |
| tech_stack_signals | Auto-filled | |
| target_market | Auto-filled | |
| value_proposition | Auto-filled | |
| headquarters | Auto-filled | |
| icp_score | Auto-filled | 1-10 score |
| icp_reasoning | Auto-filled | |
| enriched_at | Auto-filled | Timestamp |

### 4. Configure Settings

- Paste your spreadsheet URL into both Google Sheets nodes
- Update the Slack channel (default: `#leads`)
- Adjust the ICP score threshold in the "High Score Filter" node (default: >= 7)

## Customization

- **ICP criteria**: Edit the Claude prompt to match your specific buyer persona (industry, size, budget signals, etc.)
- **Score threshold**: Change the filter value in the "High Score Filter" node
- **Additional enrichment**: Add nodes to call LinkedIn, Crunchbase, or other APIs before the Claude step
- **CRM integration**: Replace or supplement Google Sheets with HubSpot, Salesforce, or Pipedrive nodes
- **Batch processing**: Add a "Read Rows" step to process existing leads in bulk instead of one-at-a-time
