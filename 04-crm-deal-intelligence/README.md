# Project 4: AI-Powered CRM Deal Intelligence & Pipeline Automation Agent

An AI agent that manages a sales pipeline instead of just logging it. It watches deals, decides its own response, remembers past flags, retries failed emails, and writes a weekly forecast.

## The problem

Deals rarely die from rejection. They die from silence: a rep gets busy, a follow-up slips, and nobody notices until the deal is gone. Most CRMs store data and wait for a human to check it.

## System overview

Three independent workflows share one Airtable base.

### 1. Deal Intake (real time)

Webhook, validation, AI risk assessment, new record in Airtable, Slack alert to the rep.

### 2. Daily Deal Health Check (scheduled, every morning)

For every open deal:

1. **Memory lookup:** search the `Agent Memory` table for prior history on this deal.
2. **Risk classification:** the AI calculates days since last contact and applies a strict rule table:
   - 0-5 days: Healthy
   - 6-14 days: At Risk
   - 15+ days: Going Cold
3. **Autonomous action selection:** the AI chooses its own response from four options based on risk, deal value, and flag history:

   | Action | When |
   |--------|------|
   | `none` | Healthy |
   | `slack_only` | At Risk, deal value under 10,000 |
   | `slack_and_email` | At Risk with value 10,000 or more, or Going Cold on early flags |
   | `urgent_escalation` | Going Cold and flagged 2+ times |

4. **Re-engagement draft:** a short email referencing the actual contact and company.
5. **Memory write-back:** update the deal's risk level and flag count, and create or update the memory record.
6. **Routing:** a Switch node sends the deal down the branch the AI chose.
7. **Self-correction:** if an email fails to send, the workflow waits, retries once, then alerts a human on Slack with the draft attached.

### 3. Weekly Pipeline Forecast (scheduled, Mondays)

Aggregates the open pipeline (total value, deal count, stages, risk levels) and has the AI write a forecast: deals likely to close, deals at risk, and recommendations. The prompt cross-checks stage against risk so a "Going Cold" deal is never listed as likely to close. The forecast is saved to Airtable and emailed.

## Airtable structure

| Table | Fields |
|-------|--------|
| Deals | Deal ID, Contact Name, Contact Email, Company, Deal Value, Stage, Notes, Last Contact Date, Risk Level, Rep Email, Times Flagged, Date Created |
| Agent Memory | Deal ID, Company, Flag Count, Last Risk Level, Last Checked Date, Action History |
| Forecasts | Week Of, Total Pipeline Value, Forecast Summary, Recommendations |

## Sample test payload (Workflow 1)

```json
{
  "contactName": "Fatima Noor",
  "email": "fatima@example.com",
  "company": "GrowthCo",
  "dealValue": 20000,
  "stage": "New",
  "notes": "Interested in enterprise plan, Q4 budget approval pending",
  "repEmail": "you@example.com"
}
```

## Test matrix for the health check

| Last contact | Deal value | Times flagged | Expected action |
|--------------|-----------|---------------|-----------------|
| Today | any | 0 | none |
| 8 days ago | 5,000 | 0 | slack_only |
| 8 days ago | 15,000 | 0 | slack_and_email |
| 20 days ago | any | 2+ | urgent_escalation |

## Tech stack

n8n, Groq (LLaMA 3.3 70B), Airtable, Slack, Gmail, Webhooks, Schedule Triggers

## Setup

1. Create the Airtable base with the three tables above. Single Select options must match exactly (`Healthy`, `At Risk`, `Going Cold`), with no leading spaces.
2. Import the three workflow JSON files.
3. Connect Airtable (token needs `data.records:read`, `data.records:write`, and `schema.bases:read`), Slack, Gmail, and Groq credentials.
4. Create the Slack channels the alert nodes post to.
5. Run the workflow manually first, then publish the scheduled ones.

## Notes from building it

- After an Airtable Update node, `$json` holds Airtable's output, not your custom fields. Reference the parsing Code node explicitly, or the Switch always falls through to its last output.
- The Loop Over Items node needs every branch, including the "none" branch, connected back to it.
- Models sometimes add text before the JSON. Extract it with a regex (`/\{[\s\S]*\}/`) before `JSON.parse`.
- A single filled-in example in the prompt fixed the empty re-engagement email problem.
- Healthy deals stay out of the memory table so it only tracks deals that need attention.
