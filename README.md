# AI Automation Portfolio | Sohaib Chaudhry

A collection of eight n8n workflow projects covering conversational AI, appointment booking, retrieval-augmented generation (RAG), document processing, multi-agent support, lead qualification, and lead generation.

The two Retell workflow exports were supplied by the portfolio owner. The four additional projects in this repository are newly generated demonstration templates, not verified paid client work. The WhatsApp booking and lead generation workflows are maintained in separate repositories and linked below. Their production deployment has not been verified.

## Project Directory

| # | Project | Workflow / Repository | Documentation |
|---|---|---|---|
| 01 | Retell AI Appointment Booking | [retell-ai-appointment-booking.json](01-retell-booking/retell-ai-appointment-booking.json) | [README](01-retell-booking/README.md) |
| 02 | Retell AI End-of-Call CRM Reporting | [retell-ai-end-of-call-crm-reporting.json](02-retell-reporting/retell-ai-end-of-call-crm-reporting.json) | [README](02-retell-reporting/README.md) |
| 03 | RAG Knowledge Assistant | [Document ingestion and indexing](03-rag-knowledge-assistant/rag-document-ingestion-and-indexing.json), [Knowledge retrieval and answering](03-rag-knowledge-assistant/rag-knowledge-retrieval-and-answering.json) | [README](03-rag-knowledge-assistant/README.md) |
| 04 | AI Intelligent Invoice Processing | [ai-intelligent-invoice-processing.json](04-document-processing/ai-intelligent-invoice-processing.json) | [README](04-document-processing/README.md) |
| 05 | AI Multi-Agent Customer Support Triage | [ai-multi-agent-customer-support-triage.json](05-multi-agent-support/ai-multi-agent-customer-support-triage.json) | [README](05-multi-agent-support/README.md) |
| 06 | AI Lead Qualification Engine | [ai-lead-qualification-engine.json](06-lead-qualification/ai-lead-qualification-engine.json) | [README](06-lead-qualification/README.md) |
| 07 | WhatsApp AI Appointment Booking Chatbot | [GitHub Repository](https://github.com/SOHAIBCHAWDRY/Booking-automation) | [README](https://github.com/SOHAIBCHAWDRY/Booking-automation/blob/main/README.md) |
| 08 | AI-Powered Lead Generation & Reporting | [GitHub Repository](https://github.com/SOHAIBCHAWDRY/Lead-generation) | [README](https://github.com/SOHAIBCHAWDRY/Lead-generation/blob/main/README.md) |

## Additional Projects

### 07 — WhatsApp AI Appointment Booking Chatbot

A conversational booking workflow designed to receive WhatsApp messages, maintain multi-turn conversation context, collect appointment information, and route confirmed booking requests to Google Calendar and Google Sheets.

**Technical highlights**

- WhatsApp Business Cloud API integration via webhooks
- Claude Sonnet for conversational booking
- Redis-based conversation memory with a 24-hour expiration
- Structured booking request extraction and conditional routing
- Google Calendar event creation and Google Sheets appointment logging

**Tech stack:** n8n, WhatsApp Business Cloud API, Anthropic Claude, Redis, Google Calendar, Google Sheets, JavaScript.

```mermaid
flowchart TD
    A[WhatsApp Message] --> B[n8n Webhook and Parsing]
    B --> C{Valid Message?}
    C -->|Yes| D[Load Redis Conversation History]
    D --> E[Claude Booking Assistant]
    E --> F[Parse AI Response]
    F --> G[Send WhatsApp Reply]
    F --> H[Save Redis Conversation]
    F --> I{Booking Requested?}
    I -->|Yes| J[Create Google Calendar Event]
    I -->|Yes| K[Log to Google Sheets]
```

[![View Repository](https://img.shields.io/badge/GitHub-View_Repository-181717?style=for-the-badge&logo=github)](https://github.com/SOHAIBCHAWDRY/Booking-automation)
[![Read Documentation](https://img.shields.io/badge/README-Documentation-2563EB?style=for-the-badge)](https://github.com/SOHAIBCHAWDRY/Booking-automation/blob/main/README.md)

### 08 — AI-Powered Lead Generation & Reporting

A scheduled lead generation workflow designed to discover business contacts via Apollo.io, normalize their data, score leads using an LLM, synchronize results with business systems, and generate summary reports.

**Technical highlights**

- Scheduled lead discovery through the Apollo.io API
- JavaScript-based data transformation
- OpenAI-powered lead scoring, priority classification, and suggested outreach reasons
- Google Sheets and HubSpot CRM integration
- Automated report generation and delivery through email and Slack

**Tech stack:** n8n, Apollo.io API, OpenAI GPT-4o mini, Google Sheets, HubSpot, Slack, SMTP, JavaScript.

```mermaid
flowchart TD
    A[Scheduled Trigger] --> B[Apollo.io API]
    B --> C[Format Lead Data]
    C --> D[OpenAI Lead Scoring]
    D --> E[Merge Lead Data and Scores]
    E --> F[Google Sheets]
    E --> G[HubSpot CRM]
    E --> H[Generate Daily Report]
    H --> I[Email Report]
    H --> J[Slack Report]
```

[![View Repository](https://img.shields.io/badge/GitHub-View_Repository-181717?style=for-the-badge&logo=github)](https://github.com/SOHAIBCHAWDRY/Lead-generation)
[![Read Documentation](https://img.shields.io/badge/README-Documentation-2563EB?style=for-the-badge)](https://github.com/SOHAIBCHAWDRY/Lead-generation/blob/main/README.md)

## Setup and Testing

1. Open the relevant project folder or linked repository and download its workflow JSON.
2. Import the workflow into n8n.
3. Configure the required credentials, service IDs, and environment-specific settings.
4. Test with synthetic inputs before enabling live triggers or connecting production systems.

The supplied WhatsApp workflow uses assumed business hours rather than a live calendar availability lookup. Validate booking conflicts, duration handling, and booking success before production use. For lead generation, verify API compatibility, per-lead data mapping, report aggregation, and appropriate data handling before deployment.

Do not publish credentials, private endpoints, or real customer or lead data.

## Author

**Sohaib Chaudhry** — AI Automation Engineer

[LinkedIn](https://www.linkedin.com/in/sohaibchaudhary/) | [GitHub](https://github.com/SOHAIBCHAWDRY)
