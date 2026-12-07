# Retell AI End-of-Call CRM Reporting

Existing supplied workflow export. No live execution was performed during packaging.

## Workflow files
- [retell-ai-end-of-call-crm-reporting.json](retell-ai-end-of-call-crm-reporting.json)

## Architecture
Retell webhook → immediate acknowledgement → filter call_analyzed → normalize analysis → Google Sheets upsert → Gmail and Slack. Uses call_id as the matching column; repeated events may still send duplicate notifications.

## Setup
Import `retell-ai-end-of-call-crm-reporting.json`. Configure Google Sheets, Gmail and Slack credentials. Replace spreadsheet, email and channel placeholders. Create a Calls sheet with headers call_id, customer_name, phone, summary, outcome, sentiment, duration_ms, ended_at, custom_analysis. Verify Retell webhook signatures upstream.

## Test
Send a synthetic call_analyzed event with call.call_id and call.call_analysis. Check sheet and notifications. Replay the event to verify row matching; test ignored event types. Early acknowledgement does not guarantee downstream delivery.

## Business value
Reduces repetitive operational work; no measured outcome is asserted here.
