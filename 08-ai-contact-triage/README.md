# 08 – AI Contact Form Triage

A contact form that uses AI to read each message, label it **Inquiry**, **Complaint** or **Spam**,
log it to Google Sheets, and take a different action for each type.
This is the kind of automation small businesses use to sort support and sales messages.

## How it works
```
Contact form → Classify message → Add category → Save to sheet → Route by category
                    ↑                                               ├→ Inquiry   → Email confirmation (to the sender)
               Gemini Flash                                         ├→ Complaint → Alert me: complaint (to me)
                                                                    ├→ Spam      → (logged only, no reply)
                                                                    └→ Fallback  → Alert me: unclear label (to me)
```

| Node | Type | What it does |
|---|---|---|
| Contact form | Form Trigger | Public form with Basic Auth and Ignore Bots |
| Classify message | Basic LLM Chain + Gemini | Returns exactly one word: Inquiry, Complaint or Spam. Retries up to 3 times on failure |
| Add category | Edit Fields | Rebuilds the item: Name, Email, Message, Category, submittedAt |
| Save to sheet | Google Sheets | Logs every message, including spam, with its category |
| Route by category | Switch | 3 rules plus a Fallback output for any unexpected AI answer |
| Email confirmation | Gmail | "Thanks for reaching out" reply, for inquiries only |
| Alert me: complaint | Gmail | Instant alert to me with the full message |
| Alert me: unclear label | Gmail | Alerts me when the AI returns an unexpected label, so I can review it by hand |

## Test results
| Name | Message | Category | Action |
|---|---|---|---|
| Ana Inquiry | Hi, how much do you charge to automate invoices? | Inquiry | Confirmation email sent ✅ |
| Ben Complaint | I was charged twice this month and nobody replied. Please fix this. | Complaint | 🚨 Alert sent ✅ |
| Win Big | CONGRATULATIONS!!! Click here to claim your FREE iPhone now | Spam | Logged only, no email ✅ |

The fallback alert and retry were added after these tests. They are built but not yet tested live; testing is planned on a self-hosted n8n instance.

## Design decisions
- **Log first, then route.** Every message is saved before the Switch, so nothing is lost, spam included.
- **Spam gets no reply.** Replying to spam confirms the address is real.
- **Fallback output.** AI answers can vary, so unexpected labels get their own branch (see Failure handling).
- The Switch compares `$('Add category').item.json.Category` instead of `$json`, because after the Sheets node `$json` holds the Sheets response, not the clean item.

## Failure handling
- **Retry:** the Gemini call retries up to 3 times, 5 seconds apart, before failing.
- **Unclear AI label:** if Gemini returns anything other than Inquiry, Complaint or Spam, the Switch's Fallback output emails me to review the message by hand. Nothing is silently dropped.
- **Workflow errors:** a shared Error Workflow emails me the failed node and error message.

## What I learned
- How to put AI in the middle of an existing workflow (on a copy, so the live version stays safe).
- Switch node: n8n numbers outputs from 0, and each value must be in **Expression** mode to be evaluated.
- Google Sheets "Append Row" isn't safe to repeat: running the step twice writes the row twice.
- Gemini free tier: about 20 requests a day per model, and each form submission uses 1.

## Setup
- Credentials needed: Google Gemini API, Google Sheets, Gmail, and Basic Auth for the form.
- Add a **Category** column to your sheet.
- Replace `your-email@example.com` in **Alert me: complaint** and **Alert me: unclear label** with your address.
- No API keys or passwords are stored in this JSON.

## Files
- `AI Contact Form Triage.json`
