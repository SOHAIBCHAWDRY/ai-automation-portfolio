# AI Lead Qualification Engine

Independent portfolio demo template, not a claim of paid client delivery.

## Workflow files
- [ai-lead-qualification-engine.json](ai-lead-qualification-engine.json)

## Architecture and setup
Validates inbound data, assesses service fit using AI, then applies transparent scoring rules for budget, company size and fit. Returns CRM-ready JSON with routing recommendation. No CRM writes or outreach are implemented; connect an authorized CRM upsert using email as a key after review. Test invalid input and threshold boundaries.

## Run locally
Import `ai-lead-qualification-engine.json` into n8n. Select Header Auth credentials on the webhook (your own secret header) and each external HTTP node (for OpenAI use Authorization: Bearer YOUR_KEY). Use the test webhook URL and send sample-input.json as POST JSON with the configured secret header. Activate only after testing.

## Limitations
No live n8n or API execution has been performed. Configure credentials, access controls, retention, and an error workflow before production. HTTP failures stop execution after retries. Never commit keys or real customer data.
