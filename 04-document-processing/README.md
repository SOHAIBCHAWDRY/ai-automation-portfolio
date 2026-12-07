# AI Intelligent Invoice Processing

Independent portfolio demo template, not a claim of paid client delivery.

## Workflow files
- [ai-intelligent-invoice-processing.json](ai-intelligent-invoice-processing.json)

## Architecture and setup
Webhook → AI extraction → deterministic field and arithmetic checks → review status. Output is a review queue payload; no actual payment, approval UI or OCR is implemented. Test mismatched totals and missing invoice IDs.

## Run locally
Import `ai-intelligent-invoice-processing.json` into n8n. Select Header Auth credentials on the webhook (your own secret header) and each external HTTP node (for OpenAI use Authorization: Bearer YOUR_KEY). Use the test webhook URL and send sample-input.json as POST JSON with the configured secret header. Activate only after testing.

## Limitations
No live n8n or API execution has been performed. Configure credentials, access controls, retention, and an error workflow before production. HTTP failures stop execution after retries. Never commit keys or real customer data.
