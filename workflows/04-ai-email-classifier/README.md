# AI Email Classifier & Auto-Responder

Classifies incoming emails into categories using Claude, then routes them automatically: urgent emails trigger Slack alerts, support requests get draft replies, spam is archived, and everything is logged.

## What It Does

1. **Gmail Trigger** monitors your inbox for new emails (every minute)
2. **Prepare Email Data** extracts subject, sender, body, and metadata
3. **Claude - Classify Email** sends the email content to Claude for categorization
4. **Parse Classification** structures Claude's response into actionable data
5. **Route by Category** uses a Switch node to branch by classification:
   - **Urgent** → Slack alert to `#urgent` channel
   - **Support** → Auto-drafts a reply via Gmail
   - **Spam** → Marks as read / archives
   - **Inquiry** → Logs to Google Sheets with labels
   - **Other** (internal, financial, etc.) → Logs to Google Sheets

## Workflow Diagram

```
                                          ┌→ [Slack Alert]        (urgent)
                                          ├→ [Draft Reply]        (support)
[Gmail] → [Prepare] → [Claude] → [Parse] → [Switch] ─┤
                                          ├→ [Archive]            (spam)
                                          ├→ [Log to Sheets]      (inquiry)
                                          └→ [Log to Sheets]      (other)
```

## Tools & Services

| Service | Purpose | Tier |
|---------|---------|------|
| Gmail | Email source + auto-responses | Free |
| Anthropic Claude API | Email classification + draft generation | Pay-per-use |
| Slack | Urgent email alerts | Free |
| Google Sheets | Email classification log | Free |

## Classification Categories

| Category | Action | Priority |
|----------|--------|----------|
| urgent | Slack alert to #urgent | High |
| support | Auto-draft response via Gmail | Medium-High |
| inquiry | Label + log to Sheets | Medium |
| spam | Mark as read / archive | Low |
| internal | Log to Sheets | Varies |
| financial | Log to Sheets | Medium |

## Setup Instructions

### 1. Import the Workflow
- Open n8n > **Workflows > Import from File** > select `workflow.json`

### 2. Configure Credentials

**Gmail OAuth2**
- Needs both read and send permissions
- Scopes: `gmail.readonly`, `gmail.modify`, `gmail.send`

**Anthropic API Key**
- Header Auth: `x-api-key` with your API key

**Google Sheets OAuth2**
- Same Google Cloud project as Gmail

**Slack OAuth2**
- App with `chat:write` scope

### 3. Prepare Google Sheets

Create a spreadsheet with an "Email Log" sheet:

| Column | Description |
|--------|-------------|
| date | Email received date |
| from | Sender address |
| subject | Email subject |
| category | AI classification |
| priority | high / medium / low |
| summary | AI-generated summary |
| confidence | Classification confidence (0-1) |
| suggested_action | Recommended next step |
| labels | Suggested labels |

### 4. Configure Settings

- Paste the spreadsheet URL into both Google Sheets nodes
- Set the Slack channel for urgent alerts (default: `#urgent`)
- Update Gmail credential in both the trigger and the draft reply nodes

## Customization

- **Custom categories**: Edit the Claude prompt to add or change categories (e.g., add "sales", "legal", "HR")
- **Confidence threshold**: Add an IF node after classification to handle low-confidence results differently
- **Auto-response templates**: Customize the draft response by adding a system prompt with your company's voice and common answers
- **VIP sender list**: Add a Code node to check against a list of VIP senders and always route to urgent
- **Gmail labels**: Add a Gmail node to automatically apply labels based on the classification
- **Multi-language**: Claude handles multiple languages — the workflow works with non-English emails without changes
