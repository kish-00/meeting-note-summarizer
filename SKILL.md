---
name: meeting-note-summarizer
description: n8n workflow that summarizes meeting transcripts via webhook using ChatGPT and saves to Notion.
version: 0.1.0
author: Kish Wachira (kish-00), Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [n8n, automation, meeting, summarizer, notion, openai, workflow]
    related_skills: []
---

# Meeting Note Summarizer Skill

An n8n workflow that automatically summarizes meeting transcripts using ChatGPT and saves them to a Notion database. Accepts transcripts via webhook, generates concise summaries with key points/decisions/action items, and returns the Notion page ID to the caller.

## When to Use

- You run n8n and want to automate meeting note summarization
- You want meeting transcripts converted to structured Notion pages (summary, date, participants, full transcript)
- You need a webhook endpoint to POST meeting data and get back a Notion page reference

Don't use for: real-time transcription (this summarizes existing transcript text), or teams without n8n/OpenAI/Notion access.

## Prerequisites

- n8n instance (self-hosted or n8n.cloud)
- OpenAI API key (ChatGPT)
- Notion API integration with a database
- Agensi account to list/install the skill

## How to Run

1. Import `workflow.json` into your n8n instance
2. Add OpenAI and Notion API credentials in n8n
3. Set `NOTION_DATABASE_ID` environment variable (or hardcode in the Notion node)
4. Activate the workflow and copy the webhook URL
5. POST meeting data to the webhook:

```json
POST /webhook/meeting-summary
{
  "title": "Weekly Team Standup",
  "participants": ["Alice", "Bob"],
  "transcript": "Full meeting transcript text here..."
}
```

6. Receive response with Notion page ID:

```json
{ "status": "success", "pageId": "notion-page-id" }
```

## Quick Reference

- `workflow.json` — the n8n workflow definition (webhook → OpenAI → Notion → respond)
- `README.md` — full setup guide with Notion database schema
- Webhook path: `/webhook/meeting-summary`
- Input: JSON with `title`, `participants`, `transcript`
- Output: `{ "status": "success", "pageId": "..." }`

## Procedure

1. Create a Notion database with properties: Title (title), Summary (text), Date (date), Participants (multi-select), Transcript (rich text)
2. Create a Notion integration and copy the Internal Integration Token
3. Add the integration to your Notion database
4. Get your OpenAI API key from platform.openai.com
5. Import `workflow.json` into n8n
6. Configure credentials: OpenAI API, Notion API
7. Set `NOTION_DATABASE_ID` env var in n8n
8. Activate the workflow
9. Copy the production webhook URL and start POSTing meeting data

## Pitfalls

- Notion database property names must match exactly: Title, Summary, Date, Participants, Transcript
- The OpenAI credential placeholder `YOUR_OPENAI_CRED_ID` must be replaced with your actual n8n credential
- The Notion credential placeholder `YOUR_NOTION_CRED_ID` must be replaced with your actual n8n credential
- Webhook URL differs between Development and Production modes in n8n
- OpenAI costs ~$0.002 per 1K tokens — cheap for summaries, but monitor usage

## Verification

- Import `workflow.json` into n8n — no import errors
- Configure both credentials and activate — workflow shows "active"
- POST test data to webhook — receive `{ "status": "success", "pageId": "..." }`
- Check Notion database — new page appears with summary, date, participants, transcript
