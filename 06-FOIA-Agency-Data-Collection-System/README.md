# Project 6: FOIA Agency Data Collection System

> **Status:** Completed

A modular 7-workflow n8n system that automatically collects government agency purchase and spending data using a three-stage escalation path: checking the agency's website, requesting records by email (FOIA), and checking an official online request portal. When automation cannot resolve a case, it routes to a human review form. All collected data passes through one shared quality-check pipeline before being logged.

## The Problem

Collecting public purchase and spending records across agencies involves slow follow-up cycles, inconsistent data availability, and repeated manual checks. Handling web checks, FOIA emails, deadline tracking, portal hand-offs, and validation inside a single workflow is brittle and hard to inspect.

## Architecture & Workflow Overview

| # | Workflow Name | Purpose |
| --- | --- | --- |
| 1 | **Agency Scheduler** | Runs daily and routes each agency to the next stage based on `collection_status`. |
| 2 | **Stage 1 – Web Collection** | Checks a known source URL or runs a basic web search for spending data. |
| 3 | **Stage 2 – FOIA Email** | Sends an official public-records request via Gmail, or flags the agency if no FOIA email is on record. |
| 4 | **FOIA Follow-up Checker** | Runs daily for agencies awaiting FOIA replies, captures incoming emails, and sends up to 3 overdue follow-ups. |
| 5 | **Stage 3 – FOIA Portal** | Checks whether a listed FOIA portal exists and is reachable, flagging working portals for human submission. |
| 6 | **Common Pipeline (Extract & Validate)** | Shared quality-check sub-workflow that validates data before appending it to permanent records. |
| 7 | **Manual Review** | Web form used by a reviewer when automation cannot resolve a case on its own. |

### How They Connect

1. **Workflow 1** reads every agency row and dispatches it to **Workflow 2**, **3**, or **5** based on status (`complete` and `awaiting_foia` are skipped).
2. **Workflows 2, 3, and 5** run their respective collection stage and advance or hand off as needed.
3. **Workflow 4** runs independently once a day to monitor agencies in `awaiting_foia`.
4. **Workflow 6** acts as the shared validation checkpoint for data coming from **Workflows 2, 4, and 7**.
5. **Workflow 7** provides the human safety net whenever automated discovery, email lookup, or validation needs manual input.

## Data Storage

All state and collected output live in a single Google Sheet named **FOIA Agency Tracker** with two tabs:

* **`Agencies` tab:** One row per agency tracking `collection_status`, known source URLs, FOIA contact details, request dates, `response_deadline`, `follow_up_count`, and manual review state.
* **`Records` tab:** One row per validated batch of spending data saved permanently by Workflow 6.

## Workflow Details & Node Breakdown

### Workflow 1 — Agency Scheduler
* **Nodes:** `Schedule Trigger`, `Get row(s) in sheet`, `Filter`, `Loop Over Items`, `Switch` (Rules mode), `Call '2 - Web Collection'`, `Call '3 - FOIA Email'`, `Call '5 - Stage 3 - FOIA Portal'`
* **Routing rules:**
  * `due` -> Workflow 2
  * `ready_for_stage2` -> Workflow 3
  * `ready_for_stage3` -> Workflow 5
  * `awaiting_foia` -> Left alone (handled by Workflow 4)
  * `complete` -> Skipped

### Workflow 2 — Stage 1: Web Collection
* **Nodes:** `When Executed by Another Workflow`, `If`, `HTTP Request`, `HTTP Request1`, `If1`, `Edit Fields` / `Edit Fields1`, `Update row in sheet` / `Update row in sheet1`, `Call '6 - Common Pipeline - Extract and...'`
* Checks a known source URL first; if empty, runs a basic search. Pages mentioning spending are forwarded to Workflow 6; otherwise the agency is marked `ready_for_stage2`.

### Workflow 3 — Stage 2: FOIA Email
* **Nodes:** `When Executed by Another Workflow`, `If`, `Send a message` (Gmail), `HTTP Request`, `Edit Fields`, `Update row in sheet` / `Update row in sheet1`
* If a FOIA email is known, sends the request email, logs today's date and a 10-day deadline, and sets status to `awaiting_foia`. If missing, flags the case as needing a FOIA email.

### Workflow 4 — FOIA Follow-up Checker
* **Nodes:** `Schedule Trigger`, `Get row(s) in sheet`, `Filter`, `If`, `Loop Over Items`, `Get many messages` (Gmail), `If1`, `Send a message` (Gmail), `Update row in sheet` / `Update row in sheet1`, `If2`, `Edit Fields`, `Call '6 - Common Pipeline - Extract and...'`
* Captures email replies and forwards them to Workflow 6. For overdue requests with fewer than 3 follow-ups, sends a follow-up email and increments `follow_up_count`. At 3 follow-ups with no reply, escalates the agency to Stage 3 (`ready_for_stage3`).

### Workflow 5 — Stage 3: FOIA Portal
* **Nodes:** `When Executed by Another Workflow`, `If`, `HTTP Request`, `Update row in sheet`, `If1`, `Update row in sheet1`, `Update row in sheet2`
* Checks whether a portal URL exists and responds. Working portals are flagged for manual web-form submission; missing or unreachable portals close the case with a 3-month cooldown.

### Workflow 6 — Common Pipeline (Extract & Validate)
* **Nodes:** `When Executed by Another Workflow`, `Code in JavaScript`, `If`, `Append row in sheet`, `Update row in sheet`, `Update row in sheet1`
* Checks incoming text for numeric amounts and spend-related terms (such as `"expenditure"` or `"purchase"`). Valid entries are appended to `Records` and marked `complete`; irrelevant text is routed to manual review instead of being saved.

### Workflow 7 — Manual Review
* **Nodes:** `On form submission`, `If`, `Edit Fields`, `Call '6 - Common Pipeline - Extract and...'`, `Update row in sheet`
* Submitting `"Yes"` with pasted data forwards the payload to Workflow 6 (selecting `"Yes"` with empty data is caught and kept in review). Submitting `"No"` closes the case with a 3-month cooldown.

## Testing Guide

| Workflow | Scenario | Expected Result |
| --- | --- | --- |
| **1 – Scheduler** | `collection_status` set to `complete` / `awaiting_foia` | Skipped / left alone |
| **1 – Scheduler** | `collection_status` set to `due` / `ready_for_stage2` / `ready_for_stage3` | Triggers Workflow 2 / 3 / 5 respectively |
| **2 – Web Collection** | Known URL or search mentions spending | Forwarded to Workflow 6 |
| **2 – Web Collection** | No spending match found | Marked `ready_for_stage2` |
| **3 – FOIA Email** | FOIA email missing / present | Flagged for email lookup / email sent with 10-day deadline and `awaiting_foia` status |
| **4 – Follow-up Checker** | Reply received / overdue (< 3) / overdue (3 sent) | Sent to Workflow 6 / follow-up sent & counter incremented / escalated to Stage 3 |
| **5 – FOIA Portal** | Portal working / missing or broken | Flagged for human submission / closed with 3-month wait |
| **6 – Common Pipeline** | Spend keywords + numbers / irrelevant text | Appended to `Records` & marked `complete` / flagged for manual review |
| **7 – Manual Review** | `"Yes"` with data / `"Yes"` empty / `"No"` | Sent to Workflow 6 / kept flagged for review / closed with 3-month wait |

## Tech Stack

* **Orchestration:** n8n (Cloud)
* **State & Data Storage:** Google Sheets (`FOIA Agency Tracker`)
* **Email:** Gmail
* **HTTP & Custom Logic:** n8n HTTP Request, JavaScript (`Code` node), n8n Form Trigger

## Operational Notes & Current Limitations

* Use a dedicated test agency ID (such as `TEST001`) in consistent uppercase formatting so test runs do not alter live agency rows.
* Automatic web/portal discovery and validation use lightweight search and keyword/number matching rather than full schema-level document parsing.
* Submitting arbitrary third-party web portal forms is intentionally handed off to a human reviewer.