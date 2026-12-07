# AI Multi-Agent Customer Support Triage

Independent portfolio demo template, not a claim of paid client delivery.

## Workflow files
- [ai-multi-agent-customer-support-triage.json](ai-multi-agent-customer-support-triage.json)

## Architecture and setup
Two sequential LLM roles (routing and specialist) with deterministic escalation policy. Returns a draft for a human or downstream helpdesk; does not send customer messages. Test billing, technical and malicious instruction inputs.

## Run locally
Import `ai-multi-agent-customer-support-triage.json` into n8n. Select Header Auth credentials on the webhook (your own secret header) and each external HTTP node (for OpenAI use Authorization: Bearer YOUR_KEY). Use the test webhook URL and send sample-input.json as POST JSON with the configured secret header. Activate only after testing.

## Limitations
No live n8n or API execution has been performed. Configure credentials, access controls, retention, and an error workflow before production. HTTP failures stop execution after retries. Never commit keys or real customer data.
