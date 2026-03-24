# n8n + AI Setup Guide

This guide covers how to set up n8n and the credentials needed to run the workflows in this collection.

## 1. Install n8n

### Option A: n8n Cloud (Easiest)
- Sign up at [n8n.io](https://n8n.io) for a hosted instance
- Free tier includes 5 active workflows
- No server management required

### Option B: Self-Hosted with Docker
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```
Access n8n at `http://localhost:5678`

### Option C: Self-Hosted with npm
```bash
npm install n8n -g
n8n start
```

## 2. Import a Workflow

1. Open your n8n instance
2. Click **Workflows** in the left sidebar
3. Click the **+** button or **Import from File**
4. Select the `workflow.json` file for the workflow you want to use
5. The workflow will load with all nodes pre-configured (credentials still need to be connected)

## 3. Credential Setup

### Anthropic API Key (Required for All Workflows)

All workflows use Claude via the Anthropic API. Set this up once and reuse across workflows.

1. Get your API key from [console.anthropic.com](https://console.anthropic.com)
2. In n8n, go to **Credentials > Add New > Header Auth**
3. Configure:
   - **Name**: `Anthropic API Key`
   - **Header Name**: `x-api-key`
   - **Header Value**: `sk-ant-...` (your API key)
4. Save

**Cost estimate**: Each workflow execution uses ~500-2000 tokens. At Claude Sonnet pricing, this is roughly $0.005-$0.02 per execution.

### Google OAuth2 (Gmail + Google Sheets)

Most workflows use Gmail and/or Google Sheets. You only need one Google Cloud project for both.

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project (or use an existing one)
3. Enable these APIs:
   - Gmail API
   - Google Sheets API
4. Go to **Credentials > Create Credentials > OAuth 2.0 Client ID**
5. Application type: **Web application**
6. Add authorized redirect URI: `https://your-n8n-domain/rest/oauth2-credential/callback`
   - For local: `http://localhost:5678/rest/oauth2-credential/callback`
7. Note the **Client ID** and **Client Secret**

**In n8n:**
- Go to **Credentials > Add New > Gmail OAuth2** (or Google Sheets OAuth2)
- Enter the Client ID and Client Secret
- Click **Connect** and authorize

### Slack OAuth2

Used for notifications and the Slack assistant bot.

1. Go to [api.slack.com/apps](https://api.slack.com/apps) > **Create New App** > **From scratch**
2. Under **OAuth & Permissions**, add Bot Token Scopes:
   - `chat:write` (send messages)
   - `channels:read` (list channels)
   - `channels:history` (read channel messages, for Slack Assistant)
   - `app_mentions:read` (detect mentions, for Slack Assistant)
3. Install to your workspace
4. Copy the **Bot User OAuth Token** (`xoxb-...`)

**In n8n:**
- Go to **Credentials > Add New > Slack OAuth2**
- Enter the token

### Airtable (Workflow 03 Only)

1. Go to [airtable.com/create/tokens](https://airtable.com/create/tokens)
2. Create a Personal Access Token with scopes:
   - `data.records:read`
   - `data.records:write`
3. Grant access to the relevant base

**In n8n:**
- Go to **Credentials > Add New > Airtable Personal Access Token**
- Enter your token

## 4. Common Configuration

### Google Sheets URLs
After importing a workflow, update all Google Sheets nodes with your actual spreadsheet URLs:
1. Open the Google Sheets node
2. Change the Document ID mode to "By URL"
3. Paste your spreadsheet URL

### Slack Channels
Update channel names in Slack nodes to match your workspace:
- `#invoices`, `#leads`, `#scraping`, `#urgent` — or whatever channels you want to use
- Create the channels in Slack first

### Testing
Before activating a workflow:
1. Click **Execute Workflow** to run it manually
2. Check each node's output by clicking on it after execution
3. Fix any credential or configuration issues
4. Once satisfied, toggle the workflow to **Active**

## 5. Troubleshooting

| Issue | Solution |
|-------|----------|
| "Authentication failed" on Google nodes | Re-authorize the OAuth connection in credentials |
| Claude API returns 401 | Check your API key in the Header Auth credential |
| Slack messages not appearing | Verify the bot is added to the target channel |
| Google Sheets "not found" | Ensure the sheet name matches exactly (case-sensitive) |
| Workflow not triggering | Make sure the workflow is set to Active (toggle in top bar) |
| Rate limit errors | Add Wait nodes between API calls or reduce polling frequency |

## 6. Cost Considerations

| Service | Free Tier | Paid |
|---------|-----------|------|
| n8n Cloud | 5 workflows, 200 executions/mo | From $24/mo |
| n8n Self-Hosted | Unlimited | Free (you pay for hosting) |
| Anthropic Claude | None (pay-per-use) | ~$3/M input tokens, ~$15/M output tokens (Sonnet) |
| Google Sheets | 15 GB storage | Google Workspace from $7.20/mo |
| Gmail | 15 GB, standard limits | Google Workspace from $7.20/mo |
| Slack | 90 days history, 10 apps | From $8.75/user/mo |
| Airtable | 1,000 records/base | From $20/seat/mo |

For a small operation running these workflows, expect roughly $5-20/month in Claude API costs depending on volume.
