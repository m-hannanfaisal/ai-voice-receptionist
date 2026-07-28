# AI Voice Receptionist — Project Guide

Repo: `ai-voice-receptionist`
An AI voice agent that handles salon/clinic appointment booking, rescheduling, cancellations, and FAQs over phone calls — built two ways (no-code and hand-coded) with an English and Urdu version.

---

## 1. Big picture

**What it does:** A caller phones a number, talks to an AI receptionist, and can book, reschedule, or cancel an appointment, or ask FAQs — entirely by voice. Every call also generates a transcript + summary emailed automatically.

**Why two backend versions:**
- **n8n version** — fast to build, visual, good for rapid prototyping and non-technical maintainers
- **FastAPI version** — hand-coded, full control, shows engineering depth for recruiters
- Both sit behind the same Vapi assistant — only the tool call URLs differ. This gives you a clean comparison to put in the README.

**Why Vapi + backend split:**
- Vapi handles the hard real-time voice problems (speech-to-text, turn-taking, interruptions, text-to-speech).
- The backend (n8n or FastAPI) owns business logic: calendar checks, bookings, lookups, transcripts.

**Call flow:**
1. Caller dials in → Vapi assistant answers
2. Assistant detects intent: book / reschedule / cancel / FAQ
3. Assistant calls a backend tool endpoint with structured data (service, date, time, phone number)
4. Backend checks Google Calendar availability, looks up/creates records in a database
5. Backend returns a result; the assistant speaks the outcome back to the caller
6. Backend sends an SMS/email booking confirmation
7. When the call ends, Vapi fires an end-of-call webhook → backend generates a transcript summary → emails it to the business owner

---

## 2. Tech stack

| Layer | Tool | Notes |
|---|---|---|
| Voice orchestration | **Vapi** | STT, LLM routing, TTS, call handling |
| Speech-to-text | Deepgram (Nova 2/3) | "Multi" mode for the Urdu version |
| LLM | Groq (Llama 3.3) or GPT-4o-mini | Also used for call summaries |
| Text-to-speech | ElevenLabs | Urdu voices/accents available |
| Backend (no-code) | **n8n** | Webhook-triggered workflow |
| Backend (hand-coded) | **FastAPI (Python)** | Same job, written by hand |
| Calendar | Google Calendar API | Availability check, create/update/delete events |
| Customer records | Google Sheets/Airtable (n8n) or SQLite (FastAPI) | Lookup by phone number, booking history |
| Confirmations | Twilio SMS or email | Sent after successful booking |
| Call transcript + summary | Vapi end-of-call webhook + LLM summary + email | Business intelligence layer |
| Phone number | Twilio | One per language version if running both live |
| Deployment (FastAPI) | Railway, Render, or Fly.io | Free tier is enough for a demo |

---

## 3. Step-by-step build

### Step 1 — Set up accounts
- [ ] Vapi account + API key
- [ ] Groq API key (reuse existing)
- [ ] ElevenLabs account
- [ ] Twilio account + phone number
- [ ] n8n instance (reuse what you already have)
- [ ] Google Cloud project with Calendar API enabled, OAuth2 credentials
- [ ] A Google Sheet/Airtable base (for the n8n version)
- [ ] Railway/Render account (for the FastAPI version)

### Step 2 — Build the n8n backend (version 1)
Build and test this fully before touching Vapi.

Create one n8n workflow with a **Webhook trigger**, routed by an `action` field:
- `check_availability` → Google Calendar node: list events → return free/busy slots
- `book_appointment` → Calendar node: create event → Sheets/Airtable node: log booking
- `cancel_appointment` → look up by phone → delete event → update record
- `reschedule_appointment` → cancel + book combined
- `get_faq_answer` → static FAQ lookup or lightweight RAG
- `call_ended` (new) → receive Vapi's end-of-call payload → Groq node: summarize transcript → Gmail/SMTP node: email owner

Test every branch independently (Postman or n8n's test webhook feature) with fake payloads before wiring up Vapi.

### Step 3 — Build the Vapi assistant (English)
- [ ] Create the Assistant in Vapi
- [ ] Write the system prompt: persona (salon receptionist), scope, tone
- [ ] Define tools: `check_availability`, `book_appointment`, `cancel_appointment`, `reschedule_appointment`, `get_faq_answer` — each pointing at the n8n webhook
- [ ] Enable Vapi's end-of-call webhook, pointed at the `call_ended` branch
- [ ] Set transcriber: Deepgram, language `en`
- [ ] Set voice: ElevenLabs English voice
- [ ] Set LLM: Groq Llama 3.3

### Step 4 — Connect a phone number and test
- [ ] Link Twilio number to the assistant
- [ ] Test book / reschedule / cancel / FAQ by real call
- [ ] Confirm the transcript summary email arrives after the call ends

### Step 5 — Debug and refine
- [ ] Check turn-taking (interruptions, pauses)
- [ ] Confirm tool calls fire with correct parameters (Vapi call logs)
- [ ] Fix n8n logic issues surfaced by real calls
- [ ] Add fallbacks for failed/timed-out tool calls

### Step 6 — Fork to Urdu
- [ ] Duplicate the Vapi assistant
- [ ] Translate the system prompt (same structure/logic)
- [ ] Set transcriber to multilingual/Urdu mode
- [ ] Pick an ElevenLabs Urdu voice
- [ ] Point tools at the same n8n webhook — no backend changes needed
- [ ] Get a second Twilio number if running both live at once
- [ ] Test the full flow in Urdu

### Step 7 — Build the FastAPI backend (version 2)
Project structure:
```
voice-agent-backend/
├── main.py              # route definitions
├── models.py             # Pydantic request/response schemas
├── calendar_service.py    # Google Calendar API wrapper
├── db.py                  # SQLite models + queries
├── summary_service.py       # Groq call to summarize transcripts
├── email_service.py          # send transcript/summary emails
├── config.py                  # env vars, API keys
├── requirements.txt
└── README.md
```
- [ ] Scaffold FastAPI app + Pydantic models for each endpoint
- [ ] Google Calendar OAuth2 service account + `calendar_service.py`
- [ ] SQLite schema for bookings/customers (phone number as key)
- [ ] Build `/check-availability`, `/book-appointment`, `/cancel-appointment`, `/reschedule-appointment`, `/faq`
- [ ] Build `/call-ended` endpoint: receive Vapi webhook → `summary_service.py` (Groq) → `email_service.py`
- [ ] Test every endpoint with curl/Postman
- [ ] Deploy to Railway/Render, get a public HTTPS URL
- [ ] Point Vapi's tools at the FastAPI URLs (same assistant config otherwise) — test end-to-end

### Step 8 — Polish for the portfolio
- [ ] Record demo calls (English + Urdu) showing book → confirm → cancel
- [ ] Write the repo README: problem, architecture diagram, tech choices, n8n vs. FastAPI comparison table, what you'd improve
- [ ] Optionally embed a "call this number" widget on your portfolio site

---

## 4. n8n vs. FastAPI comparison (for the README)

| | n8n version | FastAPI version |
|---|---|---|
| Build time | Faster | Slower |
| Flexibility | Limited to available nodes | Full control over logic/validation |
| Best for | Rapid prototyping, non-technical maintainers | Production-grade, complex logic, technical depth |

---

## 5. Suggested order of work

1. n8n backend — all branches including call summary/email, tested standalone
2. Vapi assistant — English
3. Phone number + real call testing — English (including transcript email)
4. Debug/polish — English
5. Fork to Urdu (prompt + voice + transcriber only)
6. Test — Urdu
7. FastAPI backend — mirror all n8n functionality
8. Swap Vapi's tool URLs to FastAPI, test end-to-end
9. Record demos, write README with comparison table
