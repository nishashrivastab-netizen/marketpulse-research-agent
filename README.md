# MarketPulse Research Agent

An automated AI research assistant built with **n8n**, **Google Gemini**, and **Google Sheets** that answers client queries and maintains an automated research log.

## Problem & Goal
Manually filtering client spreadsheets, researching external company info, and documenting findings takes repetitive effort. I built this AI agent to automate the entire lookup, research, and logging pipeline inside a single chat interface.

## What I Built & How It Works
* **AI Agent & Memory (`n8n` + `Google Gemini`):** Configured a conversational AI agent with **Simple Memory** to understand follow-up questions and route tasks to the right tools.
* **Internal Data Lookup (`Google Sheets` Sub-workflow):** Connected a structured client database so the agent can filter records (e.g., by city or industry) on demand.
* **External Research (`Wikipedia API`):** Enabled real-time external lookups when queries go beyond internal records.
* **Automated Audit Logging (`Google Sheets`):** Built an automated pipeline that appends every `Timestamp`, `Query`, and `Answer Summary` into a `Logs` tab immediately after each response.

## Visual Proof (Workflow & Output)
### 1. Live n8n Agent Workflow
![n8n Workflow](workflow.png)

### 2. Automated Google Sheets Output
![Google Sheets Output](sheets-output.png)

## Key Outcome & Impact
* **Zero Manual Logging:** Replaced manual copy-pasting with real-time, structured record-keeping in Google Sheets.
* **Faster Insights:** Combined internal database filtering and external web research into one instant chat response.
* **Production-Ready Architecture:** Designed a modular workflow with clean data mapping and error handling.

## Quick Setup
1. Download `MarketPulse Research Agent.json` from this repository.
2. In **n8n**, go to **Menu (`...`) -> Import from File** and upload the JSON.
3. Connect your **Google Gemini** and **Google Sheets** credentials, map your spreadsheet, and start chatting.
4.
