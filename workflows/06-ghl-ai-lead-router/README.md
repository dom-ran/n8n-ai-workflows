# GHL AI Lead Router

Automatically classifies, scores, and routes new GoHighLevel contacts using Claude AI. Hot leads get instant SMS + Slack alerts. Warm leads enter email nurture. Cold leads and spam are logged for review.

## What It Does

1. **GHL Webhook Trigger** receives new contact data from GoHighLevel (form submission, new contact, etc.)
2. **Normalize Contact Data** extracts and standardizes fields from the GHL payload
3. **Claude - Classify & Route** analyzes the contact and returns intent, urgency, lead score, pipeline recommendation, and personalized outreach copy
4. **Parse Classification** transforms Claude's response into structured routing data
5. **GHL - Update Contact Tags** writes AI-generated tags and custom fields back to the GHL contact record
6. **Route by Urgency** splits the flow based on hot / warm / cold+spam classification
7. **Hot path**: Sends personalized SMS via GHL + fires a Slack alert for immediate follow-up
8. **Warm path**: Sends a personalized email and adds to nurture sequence
9. **Cold/Spam path**: Logs for weekly pipeline review, no outreach sent

## Workflow Diagram

```
[GHL Webhook] → [Normalize] → [Claude API] → [Parse] → [Update GHL Tags] → [Route by Urgency]
                                                                                ├── HOT  → [SMS via GHL] → [Slack Alert] → [Respond]
                                                                                ├── WARM → [Email Nurture via GHL]        → [Respond]
                                                                                └── COLD → [Log]                          → [Respond]
```

## AI Classification Output

Claude scores each lead and returns:

| Field | Example |
|-------|---------|
| `intent` | `booking`, `quote_request`, `support`, `general_inquiry`, `spam` |
| `urgency` | `hot`, `warm`, `cold`, `spam` |
| `lead_score` | `8` (1-10 scale) |
| `recommended_pipeline` | `Appointment Booking` |
| `recommended_action` | `send_booking_link` |
| `personalized_sms` | `"Hi Sarah, thanks for reaching out! Here's our booking link..."` |
| `personalized_email_subject` | `"Thanks for your interest, Sarah"` |
| `personalized_email_body` | Personalized 3-4 sentence follow-up |

## Tools & Services

| Service | Purpose | Tier |
|---------|---------|------|
| GoHighLevel | CRM, contact management, SMS/email delivery | Paid (Agency plan recommended) |
| Anthropic Claude API | Lead classification, scoring, personalized copy | Pay-per-use |
| Slack | Hot lead alerts for sales team | Free |
| n8n | Workflow orchestration | Free (self-hosted) or cloud |

## Setup Instructions

### 1. Import the Workflow
- Open n8n > **Workflows > Import from File** > select `workflow.json`

### 2. Configure Credentials

**GoHighLevel API Key**
- Go to GHL > Settings > Business Profile > API Keys
- Create a new API key with Contacts read/write permissions
- In n8n: Credentials > New > Header Auth
  - Header Name: `Authorization`
  - Header Value: `Bearer YOUR_GHL_API_KEY`

**Anthropic API Key**
- In n8n: Credentials > New > Header Auth
  - Header Name: `x-api-key`
  - Header Value: your Anthropic API key

**Slack OAuth2**
- Create a Slack app with `chat:write` scope

### 3. Set Up the GHL Webhook

1. Activate the workflow in n8n — note the webhook URL (e.g., `https://your-n8n.com/webhook/ghl-lead-intake`)
2. In GoHighLevel, go to **Automation > Workflows**
3. Create a new workflow triggered by "Contact Created" or "Form Submitted"
4. Add an action: **Webhook** > paste the n8n webhook URL
5. Save and activate

### 4. Configure GHL Custom Fields

Create these custom fields in GHL (Settings > Custom Fields > Contact):

| Field Name | Key | Type |
|------------|-----|------|
| AI Lead Score | `ai_lead_score` | Number |
| AI Intent | `ai_intent` | Single Line Text |
| AI Urgency | `ai_urgency` | Single Line Text |
| AI Pipeline Recommendation | `ai_pipeline_recommendation` | Single Line Text |
| AI Score Reasoning | `ai_score_reasoning` | Multi Line Text |

### 5. Configure Environment Variables (Optional)

Set these in n8n to connect to specific GHL workflows:

| Variable | Purpose |
|----------|---------|
| `GHL_HOT_LEAD_WORKFLOW_ID` | GHL workflow ID for hot lead follow-up |
| `GHL_NURTURE_WORKFLOW_ID` | GHL workflow ID for email nurture sequence |

## Customization

- **Classification criteria**: Edit the Claude prompt to match your business type (e.g., change pipeline stages for real estate, home services, agencies)
- **Routing thresholds**: Adjust the Switch node to use lead_score instead of urgency for more granular routing
- **Additional channels**: Add WhatsApp, voicemail drop, or calendar booking nodes to the hot lead path
- **Multi-location**: Use the `locationId` field to route leads to different GHL sub-accounts
- **Logging**: Replace the Code node with Google Sheets or Airtable for persistent lead scoring analytics

## Use Cases

- **Home services** (HVAC, plumbing, roofing): Instant SMS to hot leads requesting quotes
- **Agencies**: Score and route leads across multiple client accounts
- **Med spas / dental**: Auto-send booking links when intent is detected
- **Real estate**: Classify buyer vs. seller intent, route to appropriate agent
