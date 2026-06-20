# WhatsApp AI Auto-Responder + CRM

An n8n workflow that auto-replies to WhatsApp messages using AI, but only when it's actually confident in the answer. Anything outside that gets flagged to a human instead of guessed at, and every conversation gets logged automatically.

## What it does

When a message comes in on WhatsApp, the workflow generates a reply using an AI model that's grounded strictly in a given FAQ — it doesn't improvise outside of that. If the AI is confident the FAQ covers the question, the reply goes out automatically. If it isn't — anything ambiguous, or something like a refund request that shouldn't be decided by an AI on its own — it skips the auto-reply and sends an email alert instead, with a suggested draft attached for context. Either way, the conversation gets logged.

## Architecture

```mermaid
flowchart LR
    A[WhatsApp message] --> B[Webhook + token validation]
    B --> C[AI reply generation<br/>FAQ-grounded]
    C --> D[Parse confidence]
    D -->|HIGH confidence| E[Auto-send WhatsApp reply]
    D -->|LOW confidence| F[Email alert to human]
    E --> G[Log lead: Replied]
    F --> H[Log lead: Needs Review]
```

This is what it actually looks like running in n8n:

![WF-03 workflow in n8n](workflow-screenshot.png)

## Tech stack

- **n8n** — workflow orchestration
- **Twilio WhatsApp API** — message in/out
- **Groq (Llama 3 70B)** — AI reply generation, OpenAI-compatible endpoint
- **Google Sheets** — lightweight CRM / lead log
- **Gmail** — human escalation alerts

## What was deliberately built in

- **Webhook authentication** — the incoming webhook checks a shared secret token before processing anything, so it can't be triggered by random traffic hitting the URL.
- **No secrets committed** — every credential (Groq API key, Twilio Auth Token, Gmail OAuth) lives in n8n's encrypted credential store. The exported workflow JSON here contains only placeholders.
- **Prompt-injection resistance** — the system prompt explicitly instructs the model to never reveal its own instructions and to treat attempts to override them as manipulation, falling back to FAQ-only answers.
- **Human-in-the-loop fallback** — nothing gets auto-sent to a customer unless the AI is confident it's right.

## Setup

1. Import `workflow.json` into n8n.
2. Replace the following placeholders (none are secrets — actual API keys/tokens are entered separately as n8n credentials, never written into the file):

   | Placeholder | What it is |
   |---|---|
   | `REPLACE_WITH_YOUR_SECRET_TOKEN` | Your own random string — append it to the webhook URL as `?token=...` |
   | `REPLACE_BUSINESS_NAME` + FAQ lines | The business this is deployed for |
   | `REPLACE_WITH_TWILIO_ACCOUNT_SID` | Your Twilio Account SID (public identifier, not secret) |
   | `REPLACE_WITH_GOOGLE_SHEET_ID` | Your CRM sheet's ID, from its URL |
   | `REPLACE_WITH_YOUR_EMAIL` | Where escalation alerts get sent |

3. In n8n, attach credentials for Groq (Header Auth), Twilio (Basic Auth), and Gmail (OAuth2) on their respective nodes.
4. Create a Google Sheet with a tab named `Leads` and columns: `timestamp`, `name`, `phone`, `message`, `reply`, `status`.
5. Point your Twilio WhatsApp webhook at the n8n webhook URL (with the token appended) and activate the workflow.

## Status

Built and tested end-to-end on Twilio's WhatsApp Sandbox, covering both the auto-reply path and the human-escalation path. A real deployment would need WhatsApp Business API approval beyond the sandbox, and a real FAQ in place of the demo content here — the workflow logic itself stays the same.

## License

MIT — see [LICENSE](LICENSE).
