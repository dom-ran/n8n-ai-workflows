# AI Slack Assistant

A Slack bot powered by Claude that responds to questions in designated channels, replies in threads, and logs all Q&A interactions to Google Sheets for review and training.

## What It Does

1. **Slack Trigger** listens for new messages in a designated channel
2. **Check Bot Mention** verifies the message mentions the bot and filters out bot messages (prevents loops)
3. **Should Process?** gates the workflow — only processes valid bot mentions
4. **Claude - Generate Response** sends the question to Claude with a Slack-optimized system prompt
5. **Format Response** extracts Claude's answer and prepares it for Slack
6. **Reply in Thread** posts the response as a thread reply to the original message
7. **Log Q&A to Sheets** records the question, answer, timestamp, user, and channel

## Workflow Diagram

```
[Slack Trigger] → [Check Mention] → [IF: Should Process?]
                                         ├── Yes → [Claude API] → [Format] → [Reply in Thread] → [Log to Sheets]
                                         └── No → (skip)
```

## Tools & Services

| Service | Purpose | Tier |
|---------|---------|------|
| Slack | Message trigger + bot responses | Free |
| Anthropic Claude API | Answer generation | Pay-per-use |
| Google Sheets | Q&A logging | Free |

## Setup Instructions

### 1. Create a Slack App

1. Go to [api.slack.com/apps](https://api.slack.com/apps) > **Create New App**
2. Choose "From scratch", name it (e.g., "AI Assistant"), select your workspace
3. Under **OAuth & Permissions**, add these Bot Token Scopes:
   - `app_mentions:read`
   - `channels:history`
   - `channels:read`
   - `chat:write`
4. Under **Event Subscriptions**, enable events and subscribe to:
   - `app_mention`
   - `message.channels`
5. Install the app to your workspace
6. Note the **Bot User OAuth Token** and the **Bot User ID**

### 2. Import the Workflow
- Open n8n > **Workflows > Import from File** > select `workflow.json`

### 3. Configure Credentials

**Slack OAuth2**
- Use the Bot User OAuth Token from step 1

**Anthropic API Key**
- Header Auth: `x-api-key` with your API key

**Google Sheets OAuth2**
- Standard Google OAuth setup

### 4. Configure the Workflow

- **Slack Trigger**: Set the channel ID where the bot should listen
- **Check Bot Mention**: Replace `YOUR_BOT_USER_ID` in the Code node with your actual bot user ID (find it in Slack App settings > Basic Information)
- **Google Sheets**: Create a sheet with a "Q&A Log" tab and columns: `timestamp`, `user_id`, `channel`, `question`, `response`, `thread_ts`. Paste the URL into the Sheets node.

## Q&A Log Schema

| Column | Description |
|--------|-------------|
| timestamp | When the response was generated |
| user_id | Slack user who asked |
| channel | Channel ID |
| question | The cleaned question text |
| response | Claude's full response |
| thread_ts | Slack thread timestamp (for reference) |

## Customization

- **System prompt**: Edit the Claude system prompt in the HTTP Request node to customize the bot's personality, knowledge domain, or response style
- **Knowledge base**: Add a step before Claude that fetches relevant context from a database, Notion, or file system to enable RAG (Retrieval-Augmented Generation)
- **Multi-channel**: Remove the channel filter to have the bot respond in any channel it is added to
- **Rate limiting**: Add a Code node to track usage per user and limit requests
- **Conversation memory**: Store recent thread messages and include them in the Claude prompt for multi-turn conversations
- **Slash commands**: Add a separate trigger for Slack slash commands (e.g., `/ask`) as an alternative to mentions
