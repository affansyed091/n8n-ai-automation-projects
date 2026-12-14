# AI Automation Projects with n8n

A portfolio of six end-to-end AI automation systems built with **n8n**, **Groq (LLaMA)**, and real business tools (Google Workspace, Airtable, Slack, Gmail). Each project solves a specific, realistic business problem and progresses in complexity, from a simple outreach automation to multi-workflow agentic and escalation pipelines.

Built during my AI Automation internship by **Syed Affan Bukhari** (Data Science, IMS '27).

## Projects

| # | Project | What it does | Key concepts |
| ----- | ----- | ----- | ----- |
| 1 | [AI Email Outreach Automation](./01-ai-email-automation) | Reads leads from Google Sheets, writes personalized cold emails with AI, sends via Gmail, tracks status | Loops, prompt engineering, duplicate prevention |
| 2 | [AI Support Ticket Manager](./02-ai-support-ticket-manager) | Receives support requests via webhook, classifies them with AI, routes to the right team, notifies via email + Slack | Webhooks, validation, Switch routing |
| 3 | [AI Research Agent](./03-ai-research-agent) | Takes a topic, searches the web, summarizes sources with AI, generates a styled PDF report, saves to Drive, emails it | External APIs, multi-source merging, PDF generation |
| 4 | [CRM Deal Intelligence Agent](./04-crm-deal-intelligence) | Monitors a sales pipeline daily, decides its own response to at-risk deals, remembers history, forecasts weekly | Agentic AI, memory, error handling, scheduled workflows |
| 5 | [AI Voice Booking Agent](./05-voice-booking-agent) | Voice agent for HVAC contractors that answers calls, checks Google Calendar availability, books appointments, logs inquiries in Airtable, and sends Gmail notifications | Voice AI, tool calling, custom webhooks, calendar integration |
| 6 | [FOIA Agency Data Collection System](./06-foia-agency-data-collection) | Collects government agency spending data across 7 modular workflows using a 3-stage escalation (web collection, FOIA email, FOIA portal) with follow-up loops, validation, and manual review | Sub-workflow orchestration, state tracking, scheduled follow-ups, data validation |

## Tech Stack

* **Orchestration:** n8n (Cloud)

* **LLM:** Groq (LLaMA 3.3 70B)

* **Data / CRM:** Google Sheets, Airtable

* **Communication:** Gmail, Slack

* **Storage:** Google Drive

* **Voice:** Vapi

* **Other APIs:** SerpAPI, NCBI E-utilities, PDFShift

## How to use these workflows

1. Open your n8n instance.

2. Create a new workflow, then **Import from file** and select the `.json` from a project folder.

3. Reconnect your own credentials (Google, Airtable, Slack, Groq). Credentials are never included in the exports.

4. Replace every `YOUR_...` placeholder (API keys, base IDs, emails, channel names).

5. Follow the project's README for the sample test payload and expected output.

> Exported workflows contain no secrets. Placeholders like `YOUR_API_KEY_HERE` must be replaced with your own values.

## Lessons learned

* **Reference upstream nodes explicitly**, e.g. `$('Code in JavaScript').item.json.field`. Plain `$json` often points at the wrong node after loops, Airtable updates, or Code nodes.

* **LLMs need strict, rule-table prompts** to behave deterministically. Open-ended prompts caused self-contradicting classifications until tightened.

* **Examples inside a prompt matter.** A single empty example output taught the model to leave that field empty every time.

* **Loops need a return path** back to the Loop node, or only the first item gets processed.

* **Test edge cases** (missing fields, stale dates, repeated flags), not just the happy path.

## Author

**Syed Affan Bukhari**
Data Science @ IMS '27 | AI Automation Engineer
Peshawar, Pakistan