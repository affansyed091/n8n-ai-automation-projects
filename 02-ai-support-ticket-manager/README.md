# Project 2: AI Customer Support Ticket Manager

Receives customer support requests through a webhook, classifies each one with AI, routes it to the right team, stores it, confirms to the customer by email, and alerts the team on Slack.

## The problem

Support inboxes get sorted by hand, so urgent tickets wait and the wrong team gets the wrong request.

## How it works

1. **Webhook (POST)** receives `name`, `email`, `subject`, `message`.
2. **IF** validates that all four fields are present. Incomplete requests stop here.
3. **AI analysis** (Groq/LLaMA) returns JSON with `category`, `priority`, `sentiment`, and a one-line `summary`.
4. **Code** parses the JSON and generates a Ticket ID.
5. **Switch** routes by category to one of four teams.
6. **Edit Fields** sets the assigned team for each branch.
7. **Google Sheets** appends the ticket.
8. **Gmail** sends the customer a confirmation with the Ticket ID.
9. **Slack** notifies the assigned team.

## Classification values

- **Category:** Technical Issue, Billing, Feature Request, Bug Report, General Inquiry
- **Priority:** High, Medium, Low
- **Sentiment:** Happy, Neutral, Frustrated, Angry

## Sample test payload

```json
{
  "name": "John Smith",
  "email": "john@example.com",
  "subject": "Cannot login to my account",
  "message": "I have been trying to login for 2 hours and keep getting an error. This is very frustrating."
}
```

A payload missing `message` should stop at the IF node.

## Tech stack

n8n, Webhooks, Groq (LLaMA), Google Sheets, Gmail, Slack

## Setup

1. Import `workflow.json`.
2. Connect Groq, Google Sheets, Gmail, and Slack credentials.
3. Create the Slack channels used by your routing and point the Slack node at them.
4. Use the webhook Test URL while building, then the Production URL once published.

## Notes from building it

- Webhook data arrives under `body`, so validation uses `$json.body.name` and similar.
- The Switch node in Expression mode must return a number (0-3), not text.
- Every branch of the Switch must connect to the same Sheets node, and "Include Other Input Fields" must be on in each Edit Fields node.
- Only one branch runs per ticket, so the other branches staying grey is correct.
