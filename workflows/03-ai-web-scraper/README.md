# AI Web Scraper (Scheduled)

A daily automated web scraper that fetches pages from a configurable URL list, uses Claude to extract structured data from the content, stores results in Airtable, and sends a summary report to Slack.

## What It Does

1. **Daily Schedule** triggers the workflow every 24 hours (configurable)
2. **Read URLs from Sheets** loads target URLs and extraction types from a Google Sheet
3. **Fetch Web Page** downloads each page's HTML content
4. **Clean HTML** strips non-content elements (scripts, nav, footer) and extracts readable text
5. **Claude - Extract Data** sends cleaned text to Claude with an extraction prompt tailored to the content type
6. **Parse Extracted Data** flattens Claude's response into individual rows
7. **Save to Airtable** creates a record for each extracted item
8. **Summarize Results** aggregates scrape statistics
9. **Slack - Scrape Report** posts a daily summary with item counts by source

## Workflow Diagram

```
[Schedule] → [Read URLs] → [Fetch Page] → [Clean HTML] → [Claude API] → [Parse Data] → [Airtable] → [Summarize] → [Slack]
```

## Tools & Services

| Service | Purpose | Tier |
|---------|---------|------|
| Google Sheets | URL list management | Free |
| Anthropic Claude API | Intelligent data extraction | Pay-per-use |
| Airtable | Structured data storage | Free (up to 1,000 records) |
| Slack | Daily scrape reports | Free |

## Setup Instructions

### 1. Import the Workflow
- Open n8n > **Workflows > Import from File** > select `workflow.json`

### 2. Configure Credentials

**Google Sheets OAuth2** — for reading the URL list
**Anthropic API Key** — Header Auth with `x-api-key`
**Airtable API Key** — Create a personal access token at [airtable.com/create/tokens](https://airtable.com/create/tokens)
**Slack OAuth2** — App with `chat:write` scope

### 3. Prepare the URL List

Create a Google Sheet with a "URLs" tab:

| Column | Description | Example |
|--------|-------------|---------|
| url | Full URL to scrape | `https://example.com/products` |
| extraction_type | What to extract | `products`, `jobs`, `news`, `directory`, `general` |

### 4. Set Up Airtable

Create an Airtable base with a "Scraped Data" table:

| Field | Type |
|-------|------|
| Source URL | URL |
| Extraction Type | Single Select |
| Item Title | Single Line Text |
| Item Description | Long Text |
| Item Data (JSON) | Long Text |
| Scraped At | Date |
| Batch Item Count | Number |

Update the Airtable node with your base ID (found in the Airtable URL).

### 5. Configure Settings

- Paste the Google Sheet URL into the "Read URLs from Sheets" node
- Update the Airtable base ID
- Set the Slack channel (default: `#scraping`)
- Adjust the schedule interval if needed (default: every 24 hours)

## Supported Extraction Types

| Type | Extracted Fields |
|------|-----------------|
| products | name, price, description, availability, url |
| jobs | title, company, location, salary, url |
| news | title, date, author, summary, url |
| directory | name, category, description, contact, url |
| general | title, content, date, category |

## Customization

- **Schedule frequency**: Change the interval in the Schedule Trigger node (hourly, every 6 hours, etc.)
- **Custom extraction schemas**: Edit the Claude prompt to define exactly which fields to extract for your use case
- **Change detection**: Add a Code node after Airtable to compare new results with previous scrape data and flag changes
- **Different storage**: Replace Airtable with Google Sheets, a database via HTTP Request, or any other n8n-supported service
- **Pagination**: For multi-page scraping, add a loop with page URL construction in a Code node
- **Rate limiting**: Add a Wait node between HTTP requests to avoid overwhelming target servers
