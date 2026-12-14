# AI Voice Booking Agent

> **Status:** Completed

An automated voice receptionist and appointment booking system built for local service businesses—specifically tailored for **HVAC contractors**—to answer calls, verify calendar availability, book appointments, log leads, and send notifications without losing opportunities to missed calls.

> **Delivery Model:** Packaged as a managed "done-for-you" service where backend infrastructure, webhooks, and integrations are maintained on behalf of the client.

## The Problem

Local service businesses and HVAC contractors lose high-value jobs when calls go unanswered during active jobs, peak dispatch hours, or after hours. Relying on manual callbacks delays booking and lets leads move on to competitors.

## Architecture & Flow

1. A caller speaks with a **Vapi** voice assistant powered by **Groq** (`llama-3.3-70b-versatile`) for low-latency conversation and tool calling.
2. The assistant collects caller details, service type/issue, and preferred appointment time.
3. Vapi calls the `check-and-book` webhook in **n8n Cloud** via a custom request tool.
4. n8n parses the Vapi payload and checks **Google Calendar** for scheduling conflicts.
5. **Slot Available:**
   * Create the event on **Google Calendar**.
   * Log the confirmed booking to **Airtable**.
   * Send a confirmation notification via **Gmail**.
   * Return a confirmation response via **Respond to Webhook** so Vapi speaks the confirmation to the caller.
6. **Slot Unavailable / Escalation:**
   * Log the lead in **Airtable** with a follow-up/escalation status.
   * Send an alert via **Gmail**.
   * Return an alternative/follow-up response via **Respond to Webhook** so the assistant can offer other times or escalate.
7. Callers who ask general questions without booking are routed through the `log-inquiry` webhook so their contact details and inquiry are still captured as leads.

## Webhooks

| Path | Purpose |
| ----- | ----- |
| `check-and-book` | Checks calendar availability, books appointments, or logs follow-ups/escalations |
| `log-inquiry` | Captures general questions and inquiries when no appointment is booked |

## Implemented Features

* Vapi-to-n8n architecture with branching logic for booking vs. escalation
* Google Calendar availability checking and event creation via custom tools
* Payload parsing and Airtable logging across booking, follow-up, and inquiry branches
* Gmail confirmation and escalation notifications
* Branch-specific **Respond to Webhook** nodes configured against the published production webhook URL
* General inquiry capture via the `log-inquiry` webhook

## Tech Stack

* **Voice & LLM:** Vapi, Groq (`llama-3.3-70b-versatile`)
* **Orchestration:** n8n Cloud
* **Scheduling, CRM & Alerts:** Google Calendar, Airtable, Gmail

## Operational & Troubleshooting Notes

* Always use the **Production** webhook URL and ensure the n8n workflow is published/active when testing from Vapi; a `404` typically points to an unpublished workflow or a Test URL.
* When using **Respond to Webhook** nodes, set the Webhook node's response mode to use the response node and ensure every branch reaches a response node so the caller is not left waiting.
* Keep webhook execution fast and deterministic—callers are live on the line, so payload parsing, calendar checks, and webhook responses must complete promptly.