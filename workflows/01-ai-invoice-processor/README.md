# AI Invoice Processor

Automatically extracts structured data from PDF invoices received via email using Claude's document understanding, logs everything to Google Sheets, and sends Slack notifications.

## What It Does

1. **Gmail Trigger** monitors your inbox for emails with PDF attachments
2. **Extract PDF Attachments** isolates PDF files from the email
3. **Prepare PDF for Claude** converts the attachment to base64 for the API
4. **Claude - Parse Invoice** sends the PDF to Claude with a structured extraction prompt
5. **Parse Invoice Data** transforms Claude's response into clean, tabular data
6. **Save to Google Sheets** appends or updates the invoice row (deduped by invoice number)
7. **Slack Notification** posts a summary to your invoices channel

## Workflow Diagram

```
[Gmail Trigger] → [Extract PDF] → [Prepare for Claude] → [Claude API] → [Parse Data] → [Google Sheets] → [Slack]
```

## Tools & Services

| Service | Purpose | Tier |
|---------|---------|------|
| Gmail | Email trigger + attachment source | Free |
| Anthropic Claude API | PDF parsing + data extraction | Pay-per-use |
| Google Sheets | Invoice data storage | Free |
| Slack | Notifications | Free |

## Setup Instructions

### 1. Import the Workflow
- Open your n8n instance
- Go to **Workflows > Import from File**
- Select `workflow.json`

### 2. Configure Credentials

**Gmail OAuth2**
- In n8n, go to **Credentials > New > Gmail OAuth2**
- Follow the Google Cloud Console setup to create OAuth credentials
- Grant access to read emails

**Anthropic API Key**
- Go to **Credentials > New > Header Auth**
- Name: `Anthropic API Key`
- Header Name: `x-api-key`
- Header Value: your Anthropic API key from [console.anthropic.com](https://console.anthropic.com)

**Google Sheets OAuth2**
- Go to **Credentials > New > Google Sheets OAuth2**
- Use the same Google Cloud project as Gmail

**Slack OAuth2**
- Go to **Credentials > New > Slack OAuth2**
- Create a Slack app at [api.slack.com](https://api.slack.com/apps)
- Required scopes: `chat:write`, `channels:read`

### 3. Configure Settings

- **Google Sheets**: Create a spreadsheet with an "Invoices" sheet. Add column headers: `vendor_name`, `invoice_number`, `invoice_date`, `due_date`, `total_amount`, `currency`, `tax_amount`, `subtotal`, `payment_terms`, `email_from`, `attachment_name`, `processed_at`. Paste the spreadsheet URL into the Google Sheets node.
- **Slack**: Update the channel name in the Slack node (default: `#invoices`)

## Extracted Fields

| Field | Description |
|-------|-------------|
| vendor_name | Company that issued the invoice |
| invoice_number | Unique invoice reference |
| invoice_date | Date of issue (YYYY-MM-DD) |
| due_date | Payment deadline |
| line_items | Itemized charges |
| subtotal | Pre-tax total |
| tax_amount | Tax charged |
| total_amount | Final amount due |
| currency | USD, EUR, GBP, etc. |
| payment_terms | Net 30, Due on Receipt, etc. |

## Customization

- **Filter by sender**: Add a filter in the Gmail Trigger to only process emails from specific senders (e.g., known vendors)
- **Different AI model**: Change `claude-sonnet-4-20250514` to another model in the HTTP Request body
- **Additional fields**: Edit the Claude prompt to extract custom fields relevant to your business
- **Multi-currency**: The workflow already handles multiple currencies; add a conversion step if needed
- **Error handling**: Add an error workflow to catch and alert on failed extractions
