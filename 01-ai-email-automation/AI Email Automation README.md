# Project 1: AI Email Outreach Automation

Reads leads from Google Sheets, generates a personalized cold email and subject line for each one with AI, sends it through Gmail, and marks the lead as sent so nobody is emailed twice.

## The problem

Writing a unique outreach email for every lead by hand is slow, and generic templates get ignored.

## How it works

1. **Manual Trigger** starts the run.
2. **Google Sheets** reads all rows where `Status = Pending`.
3. **Loop Over Items** processes one lead at a time.
4. **AI body generator** (Groq/LLaMA) writes an email under 150 words using the lead's name, company, role, and industry, ending with a clear call to action.
5. **AI subject generator** writes a short, natural subject line.
6. **Gmail** sends the email.
7. **Google Sheets (Update Row)** sets `Status = Sent` and records the send date.

## Duplicate prevention

Only `Pending` rows are read, and every successful send flips the row to `Sent`. A second run finds nothing to process.

## Sheet format

| Name | Company | Role | Industry | Website | Email | Status | Date Sent |
|------|---------|------|----------|---------|-------|--------|-----------|
| John Smith | ABC Solutions | HR Manager | Software | abc.com | john@abc.com | Pending | |

## Tech stack

n8n, Google Sheets, Groq (LLaMA 3.3 70B), Gmail

## Setup

1. Import `workflow.json` into n8n.
2. Connect Google Sheets, Gmail, and Groq credentials.
3. Point the Sheets nodes at your own spreadsheet and set a few rows to `Pending`.
4. Test with your own email address in the `To` field before using real leads.

## Notes from building it

- The body and subject must be referenced by node name in the Gmail node, not with `$json`.
- If the loop finds zero Pending rows it takes the `done` path, which looks like a failure but is expected.
