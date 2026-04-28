# Meeting Note Summarizer

An n8n workflow that automatically summarizes meeting transcripts using ChatGPT and saves them to a Notion database.

## Features

- Accepts meeting transcripts via webhook
- Uses OpenAI ChatGPT to generate concise summaries with key points, decisions, and action items
- Creates a new page in a Notion database with:
  - Summary
  - Date
  - Participants (multi-select)
  - Full transcript
- Returns the Notion page ID to the caller

## Prerequisites

1. **n8n instance**
2. **OpenAI API key** (ChatGPT)
3. **Notion API integration** with a database

## Setup

### 1. Notion Database

Create a new Notion database with these properties (exact names matter):

| Property Name | Type |
|---------------|------|
| Title | Title (default) |
| Summary | Text |
| Date | Date |
| Participants | Multi-select |
| Transcript | Text (or Rich Text) |

Copy the **Database ID** from the URL:
```
https://www.notion.so/your_workspace/[DATABASE_ID]?v=...
```

### 2. Notion API Integration

- Go to https://www.notion.so/my-integrations
- Create a new integration
- Copy the **Internal Integration Token**
- In your Notion database, click `...` → **Connections** → **Add integration** and select your integration

### 3. OpenAI API

- Get your API key from https://platform.openai.com/api-keys

### 4. n8n Credentials

Add credentials in n8n:
- **OpenAI API** — paste your OpenAI key
- **Notion API** — paste the integration token

### 5. Import Workflow

1. Import `workflow.json` into n8n
2. Add credentials to the nodes
3. Set environment variable `NOTION_DATABASE_ID` in n8n (or replace in node with actual ID)
4. Activate the workflow

### 6. Webhook URL

After activating, copy the webhook URL (Production or Development) and use it to POST meeting data:

```json
POST /webhook/meeting-summary
Content-Type: application/json

{
  "title": "Weekly Team Standup",
  "participants": ["Alice", "Bob", "Charlie"],
  "transcript": "Full meeting transcript text here..."
}
```

**Response:**
```json
{
  "status": "success",
  "pageId": "notion-page-id-here"
}
```

## Customization

- **Summary prompt**: Edit the `systemMessage` in the "Summarize with ChatGPT" node to change summary style
- **Word limit**: Adjust the prompt's "Keep it under 200 words"
- **Database properties**: If you add/remove properties, update the Notion node's property mapping accordingly

## Costs

- n8n: Free/paid depending on your instance
- OpenAI: ~$0.002 per 1K tokens (very cheap for meeting summaries)
- Notion API: Free within rate limits

## License

MIT
