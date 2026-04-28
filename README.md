# n8n Automation Workflows

A curated set of n8n workflows for automation, AI-assisted content generation, and data enrichment. This repository contains sanitized public exports of personal projects with credentials, tokens, spreadsheet IDs, webhook IDs, sample user data, and private email addresses removed.

## Included Workflows

### 1. AI Question Paper and Answer Key Generator
File: `workflows/ai-question-paper-and-answer-key-generator.json`

An n8n workflow that accepts exam requests through Telegram, extracts structured inputs such as board, class, subject, topic, difficulty, and marks, researches board-specific paper patterns, generates a question paper and answer key using LLMs, repairs malformed JSON if needed, converts the output to PDF, and sends the final documents back through Telegram.

Core areas:
- Telegram bot automation
- LLM orchestration with Groq and Gemini
- Search and research workflow integration
- JSON repair fallback handling
- HTML to PDF generation

### 2. AI-Powered Executive Newsletter Automation
File: `workflows/ai-powered-executive-newsletter-automation.json`

An n8n workflow that reads recent AI and robotics news from RSS sources, consolidates the inputs, uses an AI agent to create a structured executive brief, formats the result into email-friendly HTML, and sends the final newsletter to recipients from a Google Sheet.

Core areas:
- Scheduled automation
- RSS aggregation
- AI-generated structured summaries
- HTML email composition
- Gmail and Google Sheets integration

### 3. Automated Business Lead Enrichment System
File: `workflows/automated-business-lead-enrichment-system.json`

An n8n workflow that searches for local business leads, filters and enriches them with contact details such as phone numbers and Instagram profiles, and saves the cleaned output to Google Sheets.

Core areas:
- Lead collection workflow design
- Search API integration
- Regex-based extraction
- Google Sheets automation
- Data filtering and enrichment

## Important Notes

- All workflows in this repository are sanitized for public sharing.
- API keys, spreadsheet links, browser tokens, credential mappings, webhook IDs, and private email addresses have been replaced with placeholders.
- Before running any workflow, replace placeholders such as `YOUR_API_KEY`, `YOUR_SHEET_ID`, `YOUR_GID`, `YOUR_BROWSER_TOKEN`, and `your-email@example.com` with your own values.
- Reconnect credentials inside your n8n instance after importing the workflows.

## How to Use

1. Import the desired JSON workflow into n8n.
2. Recreate or reconnect the required credentials in your own n8n workspace.
3. Replace placeholder values in request headers, query parameters, sheet references, and email fields.
4. Test each workflow with your own sample data before production use.

## Tech Stack

- n8n
- JavaScript
- Telegram Bot API
- Google Sheets
- Gmail
- Groq
- Google Gemini
- Search and RSS integrations

## Repository Purpose

This repository is intended as a portfolio and learning showcase for workflow automation, AI integration, and practical system building.
