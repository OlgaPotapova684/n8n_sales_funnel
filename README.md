# Apartment Price (sales funnel) Consultant AI Agent in n8n

![Workflow Screenshot](workflow_screenshot.png)

## Overview
This n8n workflow automates the process of providing apartment price recommendations from a real estate catalog via **Telegram**. It leverages AI to analyze data from Google Sheets and respond with structured insights to user queries.

## Features
- Listens for incoming messages via Telegram.
- Retrieves apartment price data from Google Sheets.
- Uses AI to provide instant consultation on apartment costs.
- Maintains a simple memory of user queries for context.
- Appends processed results back to Google Sheets for tracking.

## Workflow Steps
1. **Telegram Trigger** – Activates the workflow when a user sends a message.
2. **AI Agent** – Processes the message and queries data using the AI model.
3. **OpenAI Chat Model** – Generates intelligent responses based on the user's request.
4. **Simple Memory** – Stores user query context to maintain conversation flow.
5. **Get row(s) in Google Sheets** – Fetches relevant apartment data from a spreadsheet.
6. **Append row in Google Sheets** – Logs user queries or AI output for record-keeping.
7. **Send a text message** – Responds to the user with AI-generated advice via Telegram.

## Technology Stack
- [n8n](https://n8n.io/) – Workflow automation platform.
- Telegram Bot API – Receives user messages and sends responses.
- [OpenAI](https://openai.com/) – Provides AI-powered consultation.
- Google Sheets API – Stores and retrieves real estate data.

## Usage
1. Clone this repository.
2. Import the workflow into your n8n instance.
3. Replace all credentials with your own for Telegram, OpenAI, and Google Sheets.
4. Click **Execute Workflow** or send a message to your Telegram bot to test the agent.

---

> **Important:** Credentials and Google Sheets links in this workflow have been removed for security. Make sure to configure your own credentials before running the workflow.
