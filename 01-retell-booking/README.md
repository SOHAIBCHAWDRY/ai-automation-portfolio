# Retell AI Appointment Booking

Existing supplied workflow export. No live execution was performed during packaging.

## Workflow files
- [retell-ai-appointment-booking.json](retell-ai-appointment-booking.json)

## Architecture
Retell custom function → webhook → Groq-powered AI agent → Google Calendar tools → webhook response. Supports availability, listing, creation, update and cancellation. The agent prompt requires timezone-aware dates, availability checks and authorized event IDs. These are prompt-level safeguards, not enforced authorization or atomic booking.

## Setup
Import `retell-ai-appointment-booking.json`, configure Groq and Google Calendar credentials, select the calendar, and connect the Retell custom function to the webhook. Add verified caller authorization and webhook authentication upstream before activation.

## Test
Send a booking request with an ISO start/end, then verify the actual calendar event. Test busy slots, invalid dates and unauthorized cancellation. Concurrent bookings require an external lock.

## Business value
Reduces repetitive operational work; no measured outcome is asserted here.
