# Personalised Outreach Agent (n8n)

A daily n8n workflow that writes and sends a personalised email to each lead in a Google Sheet, using an AI agent that researches the prospect first.

## How it works
1. **Schedule trigger** runs every day.
2. **Fetch leads** from Google Sheets (only rows not yet contacted).
3. **AI agent** (Google Gemini with Tavily web search and short-term memory) researches the lead and produces a JSON email with a subject and body.
4. **Gmail** sends the email.
5. **Mark sent** updates the sheet row so no one is emailed twice.

## Setup
1. Import `personalised-outreach-agent.json` into n8n.
2. Connect your own credentials: Google Sheets, Gmail, Gemini, Tavily.
3. Point the sheet nodes at your own sheet (the ID in the file is a placeholder).
4. Add your own system prompt and offer to the AI Agent node.

## Responsible use
Only email people you have a legitimate reason to contact, include a clear way to opt out, and follow the anti-spam laws that apply to your region and theirs.

## Tech
n8n · Google Gemini · Tavily · Gmail · Google Sheets
