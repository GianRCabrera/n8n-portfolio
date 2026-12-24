# 07 – AI Message Classifier

Uses Google Gemini to sort contact form messages into **Inquiry**, **Complaint** or **Spam**.
This is the core of many real automations: sorting support tickets, filtering leads and routing emails.

## How it works
```
Manual test → Sample messages → Classify message → Clean result
                                       ↑
                                 Gemini Flash (model)
```

| Node | Type | What it does |
|---|---|---|
| Sample messages | Code | Creates 4 test messages (no real data) |
| Classify message | Basic LLM Chain | Sends each message to the AI with a strict prompt |
| Gemini Flash | Google Gemini Chat Model | The AI model, plugged into the chain from below |
| Clean result | Edit Fields | Puts Name, Message and Category back together |

### Prompt
```
Classify this contact form message into exactly one category: Inquiry, Complaint, or Spam.
Reply with only the category word, nothing else.

Message: {{ $json.Message }}
```

## Results
| Name | Message | Category |
|---|---|---|
| Ana | Hi! How much do you charge to automate our weekly sales report? | Inquiry |
| Ben | Your form sent me 3 confirmation emails. Please fix this. | Complaint |
| Win Big | CONGRATULATIONS!!! Click here to claim your FREE iPhone now | Spam |
| Carla | Love your service! But I was charged twice last month, can I get a refund? | Complaint |

**Edge case:** Carla's message mixes praise and a problem. The AI picked **Complaint**, because the refund request is what needs action. It stayed the same across repeated runs.

## What I learned
- AI nodes in n8n are a **chain** (the prompt and logic) plus a **model** plugged in from below. The model can be swapped (Gemini, OpenAI, Claude) without changing the prompt.
- "Reply with only the category word" makes the output usable in later nodes (If, Switch).
- The AI node replaces the item with its answer (`text`). The original fields come back with
  `$('Sample messages').item.json.Name`. This works because n8n pairs each output item with its input item.
- `.trim()` removes stray spaces or line breaks the AI sometimes adds.
- AI answers can vary. In production, add a check that Category is one of the allowed words, and send anything else to human review.

## Setup
- Needs a **Google Gemini API** credential (free key from Google AI Studio).
- No API key is stored in this JSON. n8n never exports credential secrets.
- Free tier: use test data only.

## Files
- `AI Message Classifier.json`
