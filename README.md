# AI Customer Message Automation (n8n + Gemini)

An n8n workflow that receives customer messages from a contact form or any website/app (via webhook), uses Google Gemini AI to classify each message, saves it to Google Sheets, sends an automatic email reply, and alerts you instantly on Telegram and Slack when something is urgent.

![Workflow](workflow.png)

## What it does

1. **Receives messages** from two entry points:
   - n8n Form ("Contact Us": Name, Email, Phone, Message)
   - Webhook (`POST /webhook/contact-us`) for Shopify, websites, apps, or any tool that can send JSON
2. **Normalizes the data** so different field names (`name`, `full_name`, `email`, and so on) all work.
3. **Classifies each message with Gemini AI**:
   - Category: `sales`, `support`, `complaint`, `feedback`, `spam`, `other`
   - Sentiment: `positive`, `neutral`, `negative`
   - Urgency: `high`, `medium`, `low`
4. **Validates the AI answer** and sets a status:
   - `ok`: valid result
   - `review`: category is `other`, so a human should look at it
   - `check`: the AI answer was invalid or unexpected
5. **Routes the message**:
   - Valid, non-spam messages go to the `results` sheet, then get an automatic email reply (Sales, Complaint, or General template)
   - Spam goes to the `spam_row` sheet (no reply)
   - `review` and `check` messages go to the `review_row` sheet
6. **Sends urgent alerts** to Telegram and Slack when urgency is `high` or the status is `check`.

## Flow overview

```
Form / Webhook
      |
Normalize Data
      |
Gemini classify
      |
Parse Gemini Answer
      |
Validate Values  --> status: ok / review / check
      |
      +--> Needs Attention (urgency high OR status check) --> Telegram + Slack
      |
      +--> Is status ok?
              |-- no  --> Save to review row
              |-- yes --> Is Not Spam?
                            |-- no  --> Save to spam row
                            |-- yes --> Save to ok row --> Route by Category
                                                              |-- sales     --> Reply - Sales (Gmail)
                                                              |-- complaint --> Reply - Complaint (Gmail)
                                                              |-- other     --> Reply - General (Gmail)
```

## Tools used

- [n8n](https://n8n.io) (workflow automation)
- Google Gemini (message classification)
- Google Sheets (storage)
- Gmail (automatic replies)
- Telegram and Slack (urgent alerts)

## Setup

### 1. Import the workflow

In n8n: **Workflows → Import from File** and choose `Ai_Message_Intake_to_Google_sheets_clean.json`.

### 2. Create your credentials

The file contains no secrets. Create these credentials in your own n8n and attach them to the matching nodes:

| Node | Credential |
|---|---|
| Gemini classify | Google Gemini (PaLM) API |
| Save to ... row (3 nodes) | Google Sheets OAuth2 |
| Reply - ... (3 nodes) | Gmail OAuth2 |
| Telegram Urgent Alert | Telegram API (bot token from @BotFather) |
| Slack Urgent Alert | Slack OAuth2 |

### 3. Replace the placeholders

Search the workflow for these values and replace them with your own:

| Placeholder | Where to find the real value |
|---|---|
| `YOUR_GOOGLE_SHEET_ID` | The long ID in your Google Sheet URL |
| `YOUR_TELEGRAM_CHAT_ID` | Your Telegram chat ID |
| `YOUR_SLACK_CHANNEL_ID` | Pick your channel in the Slack node |
| `YOUR_CREDENTIAL_ID`, `YOUR_WORKFLOW_ID`, `YOUR_ERROR_WORKFLOW_ID` | Set automatically when you re-select your credentials / settings in n8n |

Tip: it is easiest to open each Google Sheets and Slack node and re-select your document and channel from the dropdown.

### 4. Prepare the Google Sheet

Create one spreadsheet with three tabs:

- `results` (valid messages)
- `spam_row` (spam)
- `review_row` (needs human review)

The column names in each tab must match the columns mapped in the "Save to ... row" nodes (for example `submitted_at`, `name`, `email`, `phone`).

### 5. (Optional) Error alerts

Create a small separate workflow with an **Error Trigger** and a Telegram node, then select it under **Workflow Settings → Error Workflow**. This sends you a message whenever an execution fails. It is not included in this file.

### 6. Publish the workflow

The production webhook URL only works after the workflow is published/activated:

```
https://YOUR-N8N-DOMAIN/webhook/contact-us
```

## Testing

Send a test message to the webhook (replace the URL and use a test email address):

```bash
curl -X POST "https://YOUR-N8N-DOMAIN/webhook/contact-us" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@example.com",
    "phone": "+1 (555) 010-0100",
    "message": "URGENT! My payment failed twice. Please help me right now!"
  }'
```

Expected result: a new row in the Google Sheet, an automatic email reply, and an alert in Telegram and Slack.

## Good to know

- The Gemini node retries automatically (up to 4 tries) if the API is busy.
- Gmail has daily sending limits, and the Gemini free tier has per-minute limits. For very large volumes, add batching or use a dedicated email service.
- Gemini can occasionally classify a message differently from what you expect, so check the `review_row` sheet regularly.
- Always use fake or test data in demos. Never publish real customer information.

## Need something similar?

I build custom automation workflows (n8n, AI classification, Google Sheets, email and chat integrations). _Add your contact or Fiverr gig link here._
