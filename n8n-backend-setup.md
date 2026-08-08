# n8n Backend — Setup & Test Guide

## 1. Import the workflow
1. Open your n8n instance → **Workflows** → **Import from File**
2. Select `ai-voice-receptionist-n8n-workflow.json`
3. It will appear with all 6 branches routed off a single Webhook trigger, unconnected to any credentials yet — that's expected.

## 2. Connect credentials
Click into each node below and select/add your own credential (the import doesn't carry credentials over):

- **Get Calendar Events, Create Calendar Event, Delete Calendar Event, Delete Old Event, Create New Event** → connect your Google Calendar OAuth2 credential
- **Log Booking to Sheet, Lookup Booking (Cancel), Lookup Booking (Reschedule), Update Sheet - Cancelled, Update Sheet - Rescheduled** → connect your Google Sheets OAuth2 credential, and replace `REPLACE_WITH_SHEET_ID` in each node with your actual Sheet ID
- **Summarize Transcript (Groq)** → add an HTTP Header Auth credential with header `Authorization` and value `Bearer YOUR_GROQ_API_KEY`
- **Send Summary Email** → connect your Gmail OAuth2 credential, and replace `REPLACE_WITH_OWNER_EMAIL` with the business owner's email

## 3. Set up your Google Sheet
Create a sheet named **Bookings** with these columns:
```
phone | customer_name | service | datetime | status | event_id
```

## 4. Activate the webhook
- Open the **Webhook** node, copy the **Test URL** (for now) — the **Production URL** only works once the workflow is activated (toggle top-right)
- This URL is what you'll eventually give to Vapi as the tool endpoint (Step 3 in the main guide)

## 5. Test each branch with fake payloads
Use Postman, Insomnia, or curl to POST to your webhook URL. Test one action at a time.

**check_availability**
```json
{
  "action": "check_availability",
  "date_from": "2026-08-05T00:00:00Z",
  "date_to": "2026-08-05T23:59:59Z"
}
```

**book_appointment**
```json
{
  "action": "book_appointment",
  "customer_name": "Ayesha Khan",
  "phone": "+923001234567",
  "service": "Haircut",
  "datetime": "2026-08-05T11:00:00Z",
  "datetime_end": "2026-08-05T11:30:00Z"
}
```

**cancel_appointment**
```json
{
  "action": "cancel_appointment",
  "phone": "+923001234567"
}
```

**reschedule_appointment**
```json
{
  "action": "reschedule_appointment",
  "phone": "+923001234567",
  "customer_name": "Ayesha Khan",
  "service": "Haircut",
  "new_datetime": "2026-08-06T14:00:00Z",
  "new_datetime_end": "2026-08-06T14:30:00Z"
}
```

**get_faq_answer**
```json
{
  "action": "get_faq_answer",
  "question": "What are your hours?"
}
```

**call_ended**
```json
{
  "action": "call_ended",
  "phone": "+923001234567",
  "transcript": "Customer called asking to book a haircut for Wednesday at 11am. Confirmed the slot and booked it."
}
```

curl example:
```bash
curl -X POST "https://YOUR-N8N-URL/webhook-test/voice-agent" \
  -H "Content-Type: application/json" \
  -d '{"action":"get_faq_answer","question":"What are your hours?"}'
```

## 6. What to check per branch
- Does the response come back with the right shape (`available_slots`, `status`, `answer`, etc.)?
- Did the Google Calendar event actually get created/deleted?
- Did the Sheet row get added/updated correctly?
- Did the summary email arrive for `call_ended`?

Once every branch works with fake payloads, move to Step 3 in the main guide — wiring this webhook URL into Vapi's tool definitions.

## Notes
- The `Compute Free Slots` and `FAQ Lookup` code nodes use placeholder logic (fixed business hours, a tiny static FAQ dictionary) — good enough to demo, but you'll want to expand these before treating it as production-ready.
- Node parameter names can shift slightly between n8n versions — if a node shows a red warning after import, open it and re-map the field using the same value from this file.
