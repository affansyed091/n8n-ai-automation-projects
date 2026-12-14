# Project 3: AI Research Agent

Takes a research topic, searches the web, pulls content from multiple sources, synthesizes it with AI into a structured report, converts it to a styled PDF, saves it to Google Drive, and emails it to the requester.

## The problem

Good research means opening many tabs, reading, and writing it all up. This does that end to end from one request.

## How it works

1. **Webhook (POST)** receives `topic`, `email`, `format`.
2. **IF** validates the required fields.
3. **HTTP Request (SerpAPI)** searches the web for the topic.
4. **Code** extracts the top result URLs.
5. **HTTP Request (NCBI E-utilities)** adds a second, academic source.
6. **Code** cleans the content and strips markup.
7. **Merge** combines all sources.
8. **AI synthesis** (Groq/LLaMA) writes a structured report: Executive Summary, Introduction, Key Findings, Detailed Analysis, Advantages, Challenges, Conclusion, References.
9. **Code** converts the report into a styled HTML page (cover block, typography, headings).
10. **HTTP Request (PDFShift)** converts the HTML to a PDF.
11. **Google Drive** uploads the PDF to a "Research Reports" folder.
12. **Gmail** emails a clean HTML summary with the PDF attached.

## Sample test payload

```json
{
  "topic": "Applications of Generative AI in Healthcare",
  "email": "you@example.com",
  "format": "PDF"
}
```

## Tech stack

n8n, Webhooks, SerpAPI, NCBI E-utilities, Groq (LLaMA), PDFShift, Google Drive, Gmail

## Setup

1. Import `workflow.json`.
2. Replace `YOUR_SERPAPI_KEY` and `YOUR_PDFSHIFT_KEY` with your own keys.
3. Connect Groq, Google Drive, and Gmail credentials.
4. Create a Drive folder called "Research Reports" and select it in the upload node.

## Notes from building it

- Putting raw HTML inside a JSON body breaks the request. Build the body with `JSON.stringify` or "Using Fields Below".
- Google Drive consumes the binary file after upload, so the Gmail node needs a direct connection from the PDF node to attach it.
- Stripping `#` and `**` markdown symbols from the AI text keeps the email summary readable.
- Cutting the summary at the last full sentence avoids mid-word truncation.
