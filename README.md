# Second Brain

**20 min → under 2 min/day** — that's the cut in daily placement-email review time.

A self-hosted AI-powered second brain built on n8n, Gemini 1.5 Flash, Notion, and Telegram. Automatically monitors college placement emails, generates structured summaries, extracts deadlines, and delivers instant Telegram alerts — with a RAG chatbot, job tracker, DSA progress tracker, and Next.js dashboard in progress.

## Architecture

- n8n orchestrates the pipeline, polling Gmail via Google OAuth and triggering on new placement emails.
- Gemini 1.5 Flash extracts structured data (deadlines, company, role) from raw email text.
- Notion API stores parsed entries as a structured, browsable database.
- Telegram Bot API pushes instant alerts the moment a new deadline is parsed.

## Tech

n8n · Gemini API · Google OAuth · Telegram Bot API · Notion API · ChromaDB · Next.js · Tailwind
