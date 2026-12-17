# FortyGuard Thermal Safety Automation System

> An **automated heat-safety dispatch workflow** built with the FortyGuard Temperature API, n8n, and an AI Agent to protect field delivery riders from extreme urban heat stress.

---

## Overview

Field logistics riders in hot climates face severe occupational risks from extreme ambient temperatures, high heat indices, and ground-level asphalt radiation (which often exceeds 150°F / 65°C).

This project automates daily thermal safety briefings for delivery fleets. Every morning, the workflow fetches 24-hour microclimate data from FortyGuard's Temperature API, extracts peak thermal hazard metrics with custom JavaScript, generates field safety protocols using an AI Agent with structured output, and dispatches a formatted advisory card directly to drivers on Telegram.

## Execution Screenshots

### Automated Workflow Canvas (n8n)

<p align="center">
  <img src="Screenshot 2026-12-17 075800.png" width="100%" alt="n8n Thermal Safety Dispatch Pipeline" />
</p>


### Telegram Dispatch Advisory

<p align="center">
  <img src="fortyg.png" width="45%" alt="Telegram Dispatch Advisory Part 1" />
  <img src="fortyg2.png" width="45%" alt="Telegram Dispatch Advisory Part 2" />
</p>


## Architecture & Data Flow

```text

                    ┌─────────────────────────┐
                    │ Schedule Trigger (7 AM) │
                    └────────────┬────────────┘
                                 ↓
                    ┌─────────────────────────┐
                    │    HTTP Request POST    │
                    │    /v1/env_params       │
                    └────────────┬────────────┘
                                 ↓
                    ┌─────────────────────────┐
                    │        Wait Node        │
                    │     (Async Wait 10s)    │
                    └────────────┬────────────┘
                                 ↓
                    ┌─────────────────────────┐
                    │    HTTP Request GET     │
                    │   /v1/status/{act_id}   │
                    └────────────┬────────────┘
                                 ↓
                    ┌─────────────────────────┐
                    │  JavaScript Code Node   │
                    │  (Peak Heat & Hazards)  │
                    └────────────┬────────────┘
                                 ↓
                    ┌─────────────────────────┐
                    │  AI Agent + Structured  │
                    │      Output Parser      │
                    └────────────┬────────────┘
                                 ↓
                    ┌─────────────────────────┐
                    │   Telegram Dispatch     │
                    │   (Field Driver Card)   │

                    └─────────────────────────┘

```


## Key Features
**Async Lifecycle Management**: Submits the analysis request and polls GET /v1/status/{activity_id} for completed results.

**Deterministic Normalization**: A JavaScript node parses the 24-hour hourly array, finds the daily peak heat index and apparent temperature, and flags hazard severity before passing data to the LLM.

**Structured Output Schema**: Enforces strict JSON schema validation via LangChain's Output Parser, preventing format drift and broken Markdown in the message layer.

**Operational Field Guidance**: Translates raw weather readings into practical protocols: hourly hydration targets, mandatory shade break cadence, and ground-asphalt precautions.

**Direct Field Delivery**: Formats and delivers high-contrast Markdown advisory cards directly to Telegram.

## Technology Stack

| Technology | Role |
| :--- | :--- |
| **FortyGuard Temperature API** | Geospatial microclimate analytics and environmental parameters |
| **FortyGuard Temperature MCP** | Remote tool integratio_n tested inside Roo Code (VS Code) |
| **n8n** | Workflow orchestration, async polling, and pipeline execution |
| **JavaScript (Node.js)** | Data extraction, array traversal, and peak metric calculations |
| **LangChain (Structured Output)** | Schema validation and structured response parsing |
| **Telegram Bot API** | Direct field communication and advisory delivery |


## How to Run
* Import FTSA.json into your n8n workspace.
* Configure your FortyGuard API Key under Header Auth (api-key: YOUR_KEY).
* Set your Telegram Bot token and target Chat ID.
* Execute the workflow
